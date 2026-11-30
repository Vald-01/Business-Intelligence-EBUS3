# Q05 — Pour chaque source d'acquisition, combien coûte 1 € de CA ?

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, tables `ventes` et `acquisition` (`FROM ventes`, `FROM acquisition`), ouverte en lecture seule (`duckdb -readonly`, DuckDB v1.5.5). Aucune écriture dans `donnees/`.

**La question** — Pour chaque source d'acquisition, quels sont le CA, le coût d'acquisition total et le coût pour 1 € de CA (coût ÷ CA) ?

**La requête**

Règles de `contexte.md` appliquées :

- **Côté `ventes`**, comme dans q01 à q03 :
  - virgules remplacées par des points ;
  - doublons de `vente_id` retirés ;
  - statut uniformisé, seul `livree` est gardé ;
  - période 2024-2025 ;
  - dates impossibles exclues ;
  - commandes partielles traitées ligne par ligne.
- **Grain** : `acquisition` compte 1 ligne par commande et `ventes` 1 ligne par article. Les ventes sont donc **d'abord agrégées par `commande_id`**, puis jointes.
- **Côté `acquisition`** : seules les commandes de la période sont gardées. Le coût des **commandes annulées est conservé**. C'est pourquoi on part d'`acquisition` en `LEFT JOIN` : une commande sans CA garde son coût.

```sql
-- 1. CA par commande (ventes agrégées au grain commande)
CREATE TEMP VIEW ca_par_commande AS
WITH source AS (
    SELECT vente_id, commande_id, date_key, statut,
           TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM ventes
    QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
)
SELECT commande_id, sum(montant) AS ca, count(*) AS lignes
FROM source
WHERE lower(strip_accents(trim(statut))) = 'livree'
  AND date_key BETWEEN 20240101 AND 20251231
  AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL
GROUP BY commande_id;

-- 2. Acquisition sur la période (toutes commandes, annulées comprises)
CREATE TEMP VIEW acq_periode AS
SELECT commande_id, trim(lower(source)) AS source, cout_acquisition
FROM acquisition
WHERE date_key BETWEEN 20240101 AND 20251231;

-- 3. Jointure 1-1 au grain commande, puis agrégat par source
SELECT coalesce(a.source, 'TOTAL') AS source,
       count(*)                                                    AS commandes_acquises,
       count(c.commande_id)                                        AS commandes_avec_ca,
       round(sum(coalesce(c.ca, 0)), 2)                            AS ca,
       round(sum(a.cout_acquisition), 2)                           AS cout_acquisition,
       round(sum(a.cout_acquisition) / sum(coalesce(c.ca, 0)), 4)  AS cout_par_euro_ca,
       round(sum(a.cout_acquisition) / count(*), 2)                AS cout_moyen_par_commande
FROM acq_periode a
LEFT JOIN ca_par_commande c USING (commande_id)
GROUP BY ROLLUP (a.source)
ORDER BY a.source IS NULL, cout_par_euro_ca DESC;
```

**Le résultat**

| Source | Commandes acquises | dont avec CA | CA (€) | Coût d'acquisition (€) | Coût pour 1 € de CA | Coût moyen par commande (€) |
|---|---:|---:|---:|---:|---:|---:|
| paid_search | 1 217 | 1 137 | 194 372,69 | 25 954,86 | **0,134 €** | 21,33 |
| affiliation | 242 | 229 | 45 258,09 | 3 791,46 | **0,084 €** | 15,67 |
| social | 703 | 648 | 82 573,25 | 2 367,51 | 0,029 € | 3,37 |
| email | 869 | 819 | 255 054,40 | 151,68 | 0,0006 € | 0,17 |
| organique | 812 | 769 | 148 163,24 | 0,00 | 0 € | 0,00 |
| direct | 657 | 610 | 148 818,49 | 0,00 | 0 € | 0,00 |
| **Total** | **4 500** | **4 212** | **874 240,16** | **32 265,51** | **0,037 €** | **7,17** |

**La lecture**

- **Le paid search est la source la plus chère.** Il représente 80 % du coût d'acquisition total (25 955 € sur 32 266 €) et coûte 13,4 centimes par euro de CA, pour 22 % du CA.
- **L'affiliation vient ensuite**, à 8,4 centimes par euro de CA.
- **L'email est la première source de CA** (255 054 €, soit 29 %) pour un coût quasi nul.
- **Organique et direct** ne coûtent rien et apportent ensemble 34 % du CA.
- **Sur l'ensemble**, il faut 3,7 centimes d'acquisition pour 1 € de CA.

**La vérification**

| Contrôle | Lignes | Montant (€) |
|---|---:|---:|
| Coût d'acquisition seule, sur la période | 4 500 | **32 265,51** |
| Coût après jointure au grain commande | 4 500 | **32 265,51** ✅ écart 0,00 € |
| CA après jointure | — | **874 240,16** ✅ = q01 |
| CA de `ventes` seule | 4 212 commandes | 874 240,16 |
| Commandes avec CA mais sans ligne d'acquisition | 0 | — |

```sql
SELECT 'acquisition seule' AS controle, count(*) AS n, round(sum(cout_acquisition),2) AS montant FROM acq_periode
UNION ALL SELECT 'apres jointure (grain commande)', count(*), round(sum(a.cout_acquisition),2)
  FROM acq_periode a LEFT JOIN ca_par_commande c USING (commande_id)
UNION ALL SELECT 'ERREUR : jointure au grain ligne', count(*), round(sum(a.cout_acquisition),2)
  FROM acq_periode a JOIN ventes v USING (commande_id)
UNION ALL SELECT 'CA total apres jointure', NULL, round(sum(c.ca),2)
  FROM acq_periode a LEFT JOIN ca_par_commande c USING (commande_id)
UNION ALL SELECT 'CA ventes seul', count(*), round(sum(ca),2) FROM ca_par_commande
UNION ALL SELECT 'commandes CA sans acquisition', count(*), NULL
  FROM ca_par_commande WHERE commande_id NOT IN (SELECT commande_id FROM acq_periode);
```

Qualité de la table `acquisition` :
- 4 500 lignes, soit 4 500 `commande_id` uniques ;
- 6 sources, sans variante d'écriture ;
- aucun coût vide ni négatif ;
- toutes les dates sont valides et comprises entre 20240101 et 20251231 : le filtre de période ne retire aucune ligne.

**L'impact**

| Méthode | Lignes jointes | Coût d'acquisition (€) |
|---|---:|---:|
| ❌ Jointure directe `acquisition` × `ventes` (grain ligne) | 8 779 | 60 114,88 |
| ✅ Ventes agrégées par commande, puis jointure | 4 500 | 32 265,51 |

La jointure naïve recopie le coût d'une commande sur chacun de ses articles. Elle gonfle le coût de **27 849,37 €**, soit ×1,86, et ferait presque doubler tous les ratios « coût pour 1 € de CA ».

**Points d'attention**

- **288 commandes ont un coût sans CA**, pour 2 014,85 € au total :
  - **259 commandes annulées** (1 779,52 €), dont le coût est gardé comme le prévoit `contexte.md` ;
  - **29 commandes livrées** (235,33 €) dont toutes les lignes de vente portent une date anormale (15/11/2023, 15/01/2026 ou date impossible). Leur CA est exclu, mais leur coût reste compté.
- **La date d'acquisition pourrait être la vraie date de ces commandes.** Pour 30 commandes, aucune ligne de vente n'a de date valide, alors que la date d'`acquisition` est valide et dans la période. Par exemple, la commande 451 est datée du 20231115 dans `ventes` et du 20250211 dans `acquisition`. Cela affaiblit l'hypothèse d'une simple faute de frappe sur l'année, évoquée en q02. `acquisition` pourrait donc servir à retrouver la vraie date des lignes exclues. Ce n'est pas appliqué ici, car `contexte.md` impose d'exclure ces lignes : **à faire trancher**.
  - **Suite donnée :** le groupe a décidé de ne pas utiliser la date d'`acquisition` : on ne peut pas prouver qu'elle est juste, et l'effet reste faible. Les lignes à date anormale restent exclues, comme le prévoient les règles « Période d'analyse » et « Dates impossibles ». C'est écrit dans `contexte.md`, section « Ce que nous ne savons pas », point « La vraie date des lignes exclues », comme piste d'amélioration.
