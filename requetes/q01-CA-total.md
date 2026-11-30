# Q01 — Quel est le CA total sur la période d'analyse (01/01/2024 → 31/12/2025) ?

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, table `ventes` (`FROM ventes`). Exécution en lecture seule (`duckdb -readonly`). Le fichier source n'a pas été modifié.

**La question** — Quel est le chiffre d'affaires total réalisé sur la période d'analyse (01/01/2024 → 31/12/2025), selon la définition du CA de `contexte.md` : somme de `montant_vente` effectivement encaissé, ventes livrées uniquement ?

**La requête**

```sql
-- Q01 — CA total sur la période d'analyse (01/01/2024 → 31/12/2025)
-- Source : base DuckDB, table ventes (FROM ventes)
-- Règles appliquées : contexte.md — somme de montant_vente, virgules → points,
-- doublons vente_id retirés, statut uniformisé et filtré sur "livree",
-- période 2024-2025, dates impossibles exclues.

WITH source AS (
    -- Étape 0 : conversion du texte en nombre (virgule décimale → point)
    SELECT
        vente_id,
        commande_id,
        date_key,
        statut,
        TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM ventes
),
etape1_brut AS (
    -- Étape 1 : toutes les lignes, aucun traitement
    SELECT * FROM source
),
etape2_dedup AS (
    -- Étape 2 : un seul enregistrement par vente_id
    SELECT *
    FROM source
    QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
),
etape3_statut AS (
    -- Étape 3 : statut en minuscules sans accent, on garde uniquement "livree"
    SELECT *
    FROM etape2_dedup
    WHERE lower(strip_accents(trim(statut))) = 'livree'
),
etape4_periode AS (
    -- Étape 4 : date_key est un entier AAAAMMJJ (bigint), pas une DATE
    SELECT *
    FROM etape3_statut
    WHERE date_key BETWEEN 20240101 AND 20251231
),
etape5_dates AS (
    -- Étape 5 : exclusion des dates qui n'existent pas (30/02, 31/04, 31/06…)
    SELECT *
    FROM etape4_periode
    WHERE try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL
)
SELECT '1. ca avant traitements'                AS etape, count(*) AS lignes, round(sum(montant),2) AS ca FROM etape1_brut
UNION ALL
SELECT '2. doublons vente_id retires',          count(*), round(sum(montant),2) FROM etape2_dedup
UNION ALL
SELECT '3. statut = livree',                    count(*), round(sum(montant),2) FROM etape3_statut
UNION ALL
SELECT '4. periode 2024-01-01 -> 2025-12-31',   count(*), round(sum(montant),2) FROM etape4_periode
UNION ALL
SELECT '5. dates impossibles exclues',          count(*), round(sum(montant),2) FROM etape5_dates
ORDER BY etape;
```

**Le résultat**

| Étape | Lignes | CA (€) |
|---|---:|---:|
| 1. CA avant traitements (toutes lignes, virgules converties) | 8 779 | 954 007,24 |
| 2. Doublons `vente_id` retirés | 8 607 | 935 259,66 |
| 3. Statut = `livree` | 8 119 | 886 448,84 |
| 4. Période 2024-01-01 → 2025-12-31 | 8 065 | 880 888,66 |
| 5. Dates impossibles exclues | 7 998 | 874 240,16 |

**La lecture** — Le CA retenu est **874 240,16 €**, sur **7 998 lignes de vente** livrées. L'essentiel de l'écart avec le montant toutes lignes confondues vient du filtre de statut (48 810,82 €) et du dédoublonnage (18 747,58 € de lignes en double retirées, dont 709,30 € auraient de toute façon été écartés par les filtres suivants). Les deux derniers filtres pèsent moins de 1 % chacun.

**La vérification** — Six contrôles de cohérence, puis quatre contrôles de détail, tous exécutés sous DuckDB v1.5.5 en lecture seule :

1. **Recalcul par une formulation différente** : `GROUP BY vente_id` avec `max(...)` sur les mêmes règles → 7 998 lignes / 874 240,16 €. Identique.
2. **Recalcul par `SELECT DISTINCT *`** puis agrégat → 7 998 lignes / 874 240,16 €. Identique.
3. **Unicité après dédoublonnage** : 8 607 lignes = 8 607 `vente_id` distincts, aucun doublon résiduel.
4. **Identité arithmétique** : 954 007,24 − 18 747,58 − 48 810,82 − 5 560,18 − 6 648,50 = 874 240,16 → la boucle se ferme au centime.
5. **Qualité de `montant_vente`** : 8 779 lignes, 0 NULL, 130 lignes à virgule, 0 espace parasite, 0 valeur non convertible après `trim`/`replace`, 0 négatif, 0 zéro (min 4,43 € / max 2 887,35 €). Une conversion naïve donnerait 941 289,04 € au lieu de 954 007,24 €, soit 12 718,20 € perdus — cohérent avec l'Anomalie 1 de `contexte.md`.
6. **Contrôle croisé CSV vs base DuckDB** : mêmes 8 779 lignes, mêmes 8 607 `vente_id` distincts, même CA final 874 240,16 € → écart 0,00 €. La table `ventes` est un chargement fidèle de `donnees/ventes.csv`. Ce contrôle a été lancé sur une base de travail temporaire, jamais dans `donnees/`.

*Contrôle de détail — ventilation du statut sur le jeu dédoublonné* (justifie les 8 119 / 488 lignes et le nombre de lignes sauvées par la normalisation) :

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
  FROM ventes
  QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
)
SELECT 'livree (graphie exacte)' AS filtre, count(*) AS n, round(sum(montant),2) AS ca
FROM d WHERE statut = 'livree'
UNION ALL SELECT 'Livrée',   count(*), round(sum(montant),2) FROM d WHERE statut = 'Livrée'
UNION ALL SELECT 'LIVREE',   count(*), round(sum(montant),2) FROM d WHERE statut = 'LIVREE'
UNION ALL SELECT 'annulee',  count(*), round(sum(montant),2) FROM d WHERE statut = 'annulee'
UNION ALL SELECT 'Annulée',  count(*), round(sum(montant),2) FROM d WHERE statut = 'Annulée'
UNION ALL SELECT 'ANNULEE',  count(*), round(sum(montant),2) FROM d WHERE statut = 'ANNULEE'
UNION ALL SELECT 'livree normalise', count(*), round(sum(montant),2)
FROM d WHERE lower(strip_accents(trim(statut))) = 'livree';
```

Résultat : `livree` 7 957 / 864 579,48 · `Livrée` 89 / 12 323,29 · `LIVREE` 73 / 9 546,07 · `annulee` 478 / 48 339,78 · `Annulée` 7 / 383,60 · `ANNULEE` 3 / 87,44 · **livree normalisé 8 119 / 886 448,84**.

*Contrôle de détail — sort des 172 lignes en double* (justifie la requalification du « CA fictif ») :

```sql
WITH x AS (
  SELECT *,
         TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant,
         lower(strip_accents(trim(statut))) AS statut_norm,
         (date_key BETWEEN 20240101 AND 20251231) AS in_periode,
         (try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL) AS date_valide,
         row_number() OVER (PARTITION BY vente_id ORDER BY date_key) AS rang
  FROM ventes
)
SELECT CASE
         WHEN statut_norm <> 'livree' THEN 'A. exclue par statut'
         WHEN NOT in_periode         THEN 'B. exclue par période'
         WHEN NOT date_valide        THEN 'C. exclue par date impossible'
         ELSE 'D. retenue dans le CA'
       END AS categorie,
       count(*) AS n, round(sum(montant),2) AS ca
FROM x WHERE rang > 1
GROUP BY 1 ORDER BY 1;
```

Résultat : A. 8 lignes / 631,76 € · B. 1 / 43,01 € · C. 1 / 34,53 € · **D. 162 / 18 038,28 €** · total 172 / 18 747,58 €.

*Contrôle de détail — sensibilité aux arbitrages de périmètre* :

```sql
-- même périmètre (dédoublonné, statut livree, dates valides), on ajoute un lot à la fois
WITH d AS (
  SELECT *,
         TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant,
         lower(strip_accents(trim(statut))) AS statut_norm,
         (try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL) AS date_valide
  FROM ventes
  QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
),
base AS (
  SELECT * FROM d
  WHERE statut_norm = 'livree' AND date_key BETWEEN 20240101 AND 20251231 AND date_valide
),
lot2023 AS (
  SELECT * FROM d WHERE statut_norm = 'livree' AND date_key = 20231115 AND date_valide
),
dates_impossibles AS (
  SELECT * FROM d
  WHERE statut_norm = 'livree' AND date_key BETWEEN 20240101 AND 20251231 AND NOT date_valide
)
SELECT 'a) retenu' AS scenario, count(*) AS n, round(sum(montant),2) AS ca FROM base
UNION ALL SELECT 'b) + lot 15/11/2023', count(*), round(sum(montant),2)
  FROM (SELECT * FROM base UNION ALL SELECT * FROM lot2023)
UNION ALL SELECT 'c) + dates impossibles', count(*), round(sum(montant),2)
  FROM (SELECT * FROM base UNION ALL SELECT * FROM dates_impossibles)
UNION ALL SELECT 'd) + les deux', count(*), round(sum(montant),2)
  FROM (SELECT * FROM base UNION ALL SELECT * FROM lot2023 UNION ALL SELECT * FROM dates_impossibles);
```

Résultat : a) 7 998 / 874 240,16 · b) 8 025 / 876 459,93 · c) 8 065 / 880 888,66 · d) 8 092 / 883 108,43.

*Contrôle de détail — déterminisme du dédoublonnage* :

```sql
WITH g AS (
  SELECT vente_id, count(*) AS n,
         count(DISTINCT date_key) AS n_dates,
         count(DISTINCT (commande_id, date_key, client_key, produit_key, canal_key,
                         statut, quantite, prix_unitaire, remise,
                         montant_brut, montant_vente, cout_total, marge)) AS n_rows
  FROM ventes GROUP BY vente_id
)
SELECT count(*) FILTER (WHERE n > 1)                       AS vente_id_dupliques,
       count(*) FILTER (WHERE n > 1 AND n_dates > 1)       AS dup_dates_differentes,
       count(*) FILTER (WHERE n > 1 AND n_rows > 1)        AS dup_une_colonne_differente,
       max(n) FILTER (WHERE n > 1)                         AS max_copies
FROM g;
```

Résultat : 172 `vente_id` dupliqués, **0** avec des dates différentes, **0** avec une seule colonne différente, au maximum 2 copies.

**L'impact** — Le passage du CA avant traitements au CA retenu se fait en quatre traitements, chacun chiffré :

| Étape | Lignes | CA (€) | Écart vs étape préc. (€) | Écart (%) | Part de l'écart total |
|---|---:|---:|---:|---:|---:|
| 1. CA avant traitements | 8 779 | 954 007,24 | — | — | — |
| 2. Après dédoublonnage | 8 607 | 935 259,66 | −18 747,58 | −1,97 % | 23,5 % |
| 3. Après filtre statut | 8 119 | 886 448,84 | −48 810,82 | −5,22 % | 61,2 % |
| 4. Après filtre période | 8 065 | 880 888,66 | −5 560,18 | −0,63 % | 7,0 % |
| 5. Après exclusion dates impossibles | 7 998 | 874 240,16 | −6 648,50 | −0,75 % | 8,3 % |
| **Total** | **8 779 → 7 998 (−781)** | **−79 767,08 €** | | **−8,36 %** | **100 %** |

Les pourcentages de la colonne « Écart » sont chaînés (calculés sur l'étape précédente) : ils ne s'additionnent pas. −1,97 − 5,22 − 0,63 − 0,75 = −8,57 %, alors que l'écart global réel est de −8,36 %. La dernière colonne, elle, s'additionne à 100 %.

**1. Dédoublonnage — 18 747,58 € de lignes retirées.** 172 `vente_id` apparaissent en double, soit 172 paires de lignes strictement identiques (344 lignes au total, 172 en trop). Contrôle fait : les deux copies sont identiques colonne par colonne et ont la même `date_key`, donc la ligne conservée par `QUALIFY` n'influence pas le résultat. Attention : ces 18 747,58 € ne sont pas 18 747,58 € de CA perdu. La ventilation des 172 lignes montre que 8 étaient annulées (631,76 €), 1 hors période (43,01 €) et 1 sur une date impossible (34,53 €) — soit 709,30 € qui n'auraient jamais été du CA. Le CA réellement fictif est donc de **18 038,28 €**. Le total final ne dépend pas de l'ordre des étapes (vérifié : dédoublonner en dernier redonne 7 998 lignes / 874 240,16 €), mais la répartition par étape, elle, en dépend : les montants de ce tableau sont ceux de l'ordre retenu.

**2. Uniformisation du statut — 48 810,82 € d'annulations écartées.** Les 6 graphies (`livree`, `annulee`, `Livrée`, `LIVREE`, `Annulée`, `ANNULEE`) se réduisent à 2 statuts après `lower(strip_accents(trim(statut)))`. Sur les 8 607 lignes dédoublonnées : **8 119 livrées (886 448,84 €)** et **488 annulées (48 810,82 €)**. Sans normalisation, un filtre brut sur `statut = 'livree'` oublierait **162 lignes (89 `Livrée` + 73 `LIVREE`) pour 21 869,36 €** de ventes réellement livrées : l'uniformisation ne sert donc pas seulement à exclure les annulations, elle évite aussi de perdre du CA. (Ce compte de 162 lignes vaut sur le jeu dédoublonné ; sur les 8 779 lignes brutes, ce serait 165 lignes.)

**3. Filtre période — 5 560,18 € hors fenêtre.** 54 lignes livrées sont exclues : 27 au **15/11/2023** (2 219,77 €) et 27 au **15/01/2026** (3 340,41 €). Deux réserves à signaler. D'abord, `contexte.md` ne mentionne que les ventes de début 2026, or il existe aussi un lot au 15/11/2023 : la règle du métier est incomplète sur ce point, et on ne peut pas trancher entre une saisie erronée (15/11/2025 ?) et une vraie journée de ventes — le fichier ne le suppose pas. Ensuite, la justification de la règle (« mois incomplets ») ne correspond pas aux données : 2026 ne contient qu'un seul jour (15/01/2026), pas des mois. Le choix d'exclure est le même dans les deux cas ; le montant, lui, change bien de 5 560,18 €.

**Suite donnée :** le groupe a décidé d'exclure les deux journées du 15/11/2023 et du 15/01/2026 : ce sont des journées isolées, hors du calendrier `dates.csv`, et on ne peut pas savoir si ce sont de vraies ventes ou des erreurs de saisie. C'est écrit dans `contexte.md`, section « Les règles du métier », règle « Période d'analyse », et dans « Anomalie 4 : Dates hors période et dates impossibles ». La justification retenue n'est plus « mois incomplets » mais « journées isolées hors calendrier ».

**4. Dates impossibles — 6 648,50 € retirés, et ce n'est pas théorique.** Trois dates inexistantes apparaissent dans les données : **20240230** (26 lignes, 2 480,26 €), **20240431** (20 lignes, 1 338,95 €) et **20250631** (26 lignes, 3 148,43 €), soit 72 lignes / 6 967,64 € avant traitements. Après dédoublonnage et filtre statut, **67 lignes / 6 648,50 €** sont réellement retirés. Ces dates tombent **à l'intérieur** de la période 2024-2025 : l'exclusion pèse −0,75 % du CA et ne peut pas être traitée comme un cas marginal. Cette étape est imposée par `contexte.md`, pas une initiative. Sa place dans le funnel est en revanche un choix : si les dates étaient validées avant le filtre de période, l'étape « période » afficherait 6 648,50 € de plus et cette étape 0 €. Le CA final, lui, ne bouge pas.

**Sensibilité du résultat aux arbitrages de périmètre.** Le chiffre de 874 240,16 € dépend de deux choix de périmètre, tous deux imposés par `contexte.md` mais dont l'effet mérite d'être connu :

| Hypothèse | Lignes | CA (€) |
|---|---:|---:|
| a) Retenu (2024-2025, dates impossibles exclues) | 7 998 | 874 240,16 |
| b) + lot du 15/11/2023 | 8 025 | 876 459,93 |
| c) + dates impossibles | 8 065 | 880 888,66 |
| d) + les deux | 8 092 | 883 108,43 |

L'amplitude est de 8 868,27 € (1,0 %). Le chiffre de tête reste 874 240,16 € ; les autres valeurs ne sont là que pour montrer ce que pèsent les règles, pas pour proposer une alternative.

**Note technique — `date_key` n'est pas une date.** La colonne est un `bigint` au format AAAAMMJJ (bornes réelles observées : 20231115 → 20260115). `CAST(date_key AS DATE)` échoue avec `Conversion Error: Unimplemented type for cast (BIGINT -> DATE)` et `TRY_CAST` renvoie NULL sur 8 779 lignes sur 8 779. C'est pourquoi la période est filtrée par un `BETWEEN` d'entiers, puis les dates sont validées par `try_strptime` avant agrégation. Requête rejouable telle quelle sur DuckDB v1.5.5 : `strip_accents` et `try_strptime` proviennent de l'extension `icu`, liée statiquement et chargée par défaut ; aucun `INSTALL` ni `LOAD` n'est nécessaire.

**Limites**

- Les 172 doublons sont strictement identiques sur toutes les colonnes (0 divergence vérifiée), donc le dédoublonnage ne perd aucune information — mais `QUALIFY ... ORDER BY date_key` n'est pas un ordre total (les deux copies ont la même date) ; il n'est déterministe ici que parce que les copies sont identiques. Sur un futur jeu où des doublons divergeraient, il faudrait un critère de départage explicite.
- Le lot du 15/11/2023 n'est pas couvert par `contexte.md` : la décision d'exclure est prise par analogie avec la règle de période, elle n'est pas écrite noir sur blanc. À faire trancher et à ajouter dans `contexte.md` si confirmé.
  - **Suite donnée :** le groupe a décidé d'exclure les deux journées du 15/11/2023 et du 15/01/2026 : ce sont des journées isolées, hors du calendrier `dates.csv`, et on ne peut pas savoir si ce sont de vraies ventes ou des erreurs de saisie. C'est écrit dans `contexte.md`, section « Les règles du métier », règle « Période d'analyse », et dans « Anomalie 4 : Dates hors période et dates impossibles ».
- Le CA est une somme de lignes de vente ; il ne tient pas compte des retours (`retours.csv`), qui relèvent de l'axe qualité et non de cette question.
