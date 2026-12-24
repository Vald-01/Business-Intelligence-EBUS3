# Q02 — Panier moyen par année et par canal, évolution mensuelle du CA, de la marge et des commandes (2024-2025)

**Source** — CSV en direct : `FROM 'donnees/ventes.csv'` joint en `LEFT JOIN` à `'donnees/canaux.csv'` sur `canal_key`. La base DuckDB n'a pas été utilisée. Exécution avec DuckDB v1.5.5 (CLI), sans écrire dans `donnees/`.

**La question** — Quel est le panier moyen (CA ÷ nombre de commandes distinctes) par année et par canal, et comment évoluent le CA, la marge et le nombre de commandes mois par mois en 2024 et 2025 ?

**La requête**

Les règles de `contexte.md` sont appliquées comme dans q01 : virgules → points, doublons `vente_id` retirés, statut uniformisé avec seulement `livree` conservé, période 20240101 → 20251231, dates impossibles exclues. Le `LEFT JOIN` vers `canaux` ne perd aucune ligne (0 `canal_key` orpheline).

```sql
-- Socle commun : lignes de vente « propres », lues directement dans les CSV
CREATE TEMP VIEW ventes_propres AS
WITH source AS (
    SELECT
        v.vente_id, v.commande_id, v.date_key, v.statut, v.marge,
        coalesce(c.canal, 'canal inconnu') AS canal,
        TRY_CAST(replace(trim(v.montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM 'donnees/ventes.csv' v
    LEFT JOIN 'donnees/canaux.csv' c ON v.canal_key = c.canal_key
    QUALIFY row_number() OVER (PARTITION BY v.vente_id ORDER BY v.date_key) = 1
)
SELECT *, date_key // 10000 AS annee, date_key // 100 AS mois   -- date_key = entier AAAAMMJJ
FROM source
WHERE lower(strip_accents(trim(statut))) = 'livree'
  AND date_key BETWEEN 20240101 AND 20251231
  AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL;

-- A. Panier moyen par année × canal (+ sous-totaux par année et total)
SELECT annee, canal,
       count(DISTINCT commande_id)                           AS commandes,
       round(sum(montant), 2)                                AS ca,
       round(sum(montant) / count(DISTINCT commande_id), 2)  AS panier_moyen
FROM ventes_propres
GROUP BY GROUPING SETS ((annee, canal), (annee), ())
ORDER BY annee NULLS LAST, canal NULLS LAST;

-- B. Évolution mensuelle
SELECT mois,
       count(DISTINCT commande_id)                           AS commandes,
       round(sum(montant), 2)                                AS ca,
       round(sum(marge), 2)                                  AS marge,
       round(100 * sum(marge) / sum(montant), 1)             AS taux_marge_pct,
       round(sum(montant) / count(DISTINCT commande_id), 2)  AS panier_moyen
FROM ventes_propres
GROUP BY ROLLUP (mois)
ORDER BY mois NULLS LAST;

-- C. Rythme dans l'année : poids de novembre-décembre et d'août, mois le plus faible
WITH m AS (
    SELECT annee, mois % 100 AS num_mois, sum(montant) AS ca
    FROM ventes_propres GROUP BY annee, mois
)
SELECT annee,
       round(100 * sum(ca) FILTER (WHERE num_mois IN (11, 12)) / sum(ca), 1) AS part_nov_dec_pct,
       round(100 * sum(ca) FILTER (WHERE num_mois = 8) / sum(ca), 1)         AS part_aout_pct,
       round(100.0 / 12, 1)                                                  AS part_mois_moyen_pct,
       arg_min(num_mois, ca)                                                 AS mois_le_plus_faible,
       round(min(ca), 2)                                                     AS ca_mois_le_plus_faible
FROM m GROUP BY annee ORDER BY annee;
```

**Le résultat**

*A. Panier moyen par année et par canal*

| Année | Canal | Commandes | CA (€) | Panier moyen (€) |
|---|---|---:|---:|---:|
| 2024 | magasin | 274 | 55 485,75 | 202,50 |
| 2024 | marketplace | 415 | 81 436,83 | 196,23 |
| 2024 | mobile | 479 | 107 821,51 | 225,10 |
| 2024 | web | 779 | 150 844,41 | 193,64 |
| **2024** | **tous** | **1 947** | **395 588,50** | **203,18** |
| 2025 | magasin | 242 | 54 113,35 | 223,61 |
| 2025 | marketplace | 452 | 80 883,42 | 178,95 |
| 2025 | mobile | 853 | 184 351,98 | 216,12 |
| 2025 | web | 718 | 159 302,91 | 221,87 |
| **2025** | **tous** | **2 265** | **478 651,66** | **211,33** |
| **2024-2025** | **tous** | **4 212** | **874 240,16** | **207,56** |

*B. Évolution mensuelle*

| Mois | Commandes | CA (€) | Marge (€) | Taux de marge | Panier moyen (€) |
|---|---:|---:|---:|---:|---:|
| 2024-01 | 115 | 23 380,39 | 7 689,16 | 32,9 % | 203,31 |
| 2024-02 | 104 | 20 106,34 | 6 120,96 | 30,4 % | 193,33 |
| 2024-03 | 153 | 32 138,37 | 9 112,57 | 28,4 % | 210,05 |
| 2024-04 | 141 | 26 533,33 | 9 386,55 | 35,4 % | 188,18 |
| 2024-05 | 171 | 31 959,65 | 10 766,17 | 33,7 % | 186,90 |
| 2024-06 | 144 | 29 101,84 | 9 561,27 | 32,9 % | 202,10 |
| 2024-07 | 159 | 32 502,10 | 11 479,78 | 35,3 % | 204,42 |
| 2024-08 | 105 | 21 452,88 | 7 602,53 | 35,4 % | 204,31 |
| 2024-09 | 136 | 29 422,88 | 9 688,90 | 32,9 % | 216,34 |
| 2024-10 | 187 | 42 374,30 | 14 038,99 | 33,1 % | 226,60 |
| 2024-11 | 248 | 48 052,33 | 15 311,19 | 31,9 % | 193,76 |
| 2024-12 | 284 | 58 564,09 | 20 054,62 | 34,2 % | 206,21 |
| 2025-01 | 132 | 23 205,87 | 7 995,45 | 34,5 % | 175,80 |
| 2025-02 | 139 | 34 883,39 | 11 597,49 | 33,2 % | 250,96 |
| 2025-03 | 160 | 34 090,41 | 11 089,95 | 32,5 % | 213,07 |
| 2025-04 | 174 | 32 973,63 | 10 718,24 | 32,5 % | 189,50 |
| 2025-05 | 187 | 36 339,54 | 12 562,05 | 34,6 % | 194,33 |
| 2025-06 | 184 | 36 167,89 | 11 647,79 | 32,2 % | 196,56 |
| 2025-07 | 161 | 31 558,94 | 10 395,42 | 32,9 % | 196,02 |
| 2025-08 | 103 | 25 741,23 | 7 404,61 | 28,8 % | 249,91 |
| 2025-09 | 191 | 40 567,16 | 12 901,20 | 31,8 % | 212,39 |
| 2025-10 | 211 | 51 970,10 | 14 992,81 | 28,8 % | 246,30 |
| 2025-11 | 298 | 65 287,13 | 20 607,72 | 31,6 % | 219,08 |
| 2025-12 | 325 | 65 866,37 | 22 447,02 | 34,1 % | 202,67 |
| **Total** | **4 212** | **874 240,16** | **285 172,44** | **32,6 %** | **207,56** |

Par année : 2024 → marge 130 812,69 € (33,1 %) · 2025 → marge 154 359,75 € (32,2 %).

*C. Rythme dans l'année*

| Année | Part de novembre-décembre | Part d'août | Part d'un mois moyen | Mois le plus faible |
|---|---:|---:|---:|---|
| 2024 | **27,0 %** | 5,4 % | 8,3 % | février (20 106,34 €) |
| 2025 | **27,4 %** | 5,4 % | 8,3 % | janvier (23 205,87 €) |

Août est un creux d'été (5,4 % du CA de l'année, entre juillet et septembre), mais ce n'est pas le mois le plus faible de l'année.

**La lecture** — De 2024 à 2025, le CA progresse de **+21,0 %**. Cette hausse vient surtout du volume (commandes **+16,3 %**) et un peu du panier (**203,18 → 211,33 €, +4,0 %**). La marge progresse moins vite (+18,0 %) : le taux perd 0,8 point (33,07 % → 32,25 %, voir q10). Le **mobile** porte la croissance (479 → 853 commandes, +71 % de CA). Le panier de la **marketplace** recule (−8,8 %) et le **magasin** perd des commandes (−11,7 %). Le rythme est le même les deux années : novembre et décembre font **27,0 % puis 27,4 % du CA annuel**, soit plus de trois mois moyens. Août est un creux d'été (5,4 % chaque année), mais les mois les plus faibles sont février 2024 et janvier 2025 (bloc C).

**La vérification**

1. **Raccord avec q01** : 7 998 lignes, **874 240,16 €**. On retrouve au centime le CA de q01, calculé sur la base DuckDB. Ici, il est calculé sur les CSV.
2. **Aucune commande comptée deux fois** : la somme des commandes par mois (4 212) et la somme par année × canal (4 212) sont égales au total distinct. Aucune commande ne mélange plusieurs canaux, plusieurs statuts, ou plusieurs mois après filtres.
3. **Colonne `marge`** : elle est cohérente avec la règle `marge = montant_vente − cout_total`. Sur 7 998 lignes, l'écart maximal est de 0,01 € (2 lignes, arrondi).

**L'impact**

| Scénario (même période, dates impossibles exclues) | Commandes | CA (€) | Panier moyen (€) |
|---|---:|---:|---:|
| Naïf : sans dédoublonnage, `statut = 'livree'` brut | 4 175 | 869 095,61 | 208,17 |
| Sans dédoublonnage, statut normalisé | 4 212 | 892 278,44 | 211,84 |
| **Retenu (toutes les règles)** | **4 212** | **874 240,16** | **207,56** |

- Le **dédoublonnage** ne change pas le nombre de commandes : les doublons sont des lignes d'une commande déjà comptée. En revanche, il retire 18 038,28 € de CA. Sans lui, le panier serait gonflé de **+4,28 €**.
- Sans **normalisation du statut**, 37 commandes livrées (`Livrée`, `LIVREE`) disparaîtraient du dénominateur.

**Point d'attention — commandes à cheval sur plusieurs dates.** Dans le CSV dédoublonné, 98 commandes ont des lignes sur plusieurs `date_key`. Dans tous les cas, au moins une des dates est anormale : 15/11/2023, 15/01/2026 ou une date impossible. Un exemple : la commande 143 a des lignes au 20231115 et au 20251115. Cela va dans le sens d'une erreur de saisie de l'année, sans le prouver. Après filtres, plus aucune commande n'est à cheval, mais **91 commandes sont gardées partiellement** : on compte leurs lignes valides et on exclut leurs lignes datées hors période ou impossibles. C'est conforme à `contexte.md`, qui raisonne ligne par ligne. Le cas des commandes partielles n'y est pas tranché explicitement : **à signaler et à faire valider**.

**Suite donnée :** le groupe a validé le traitement ligne par ligne : on garde les lignes valides et on exclut les autres, même si la commande n'est comptée qu'en partie. C'est écrit dans `contexte.md`, section « Les règles du métier », règle « Commandes partielles ».
