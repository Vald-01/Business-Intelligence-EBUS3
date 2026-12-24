# Q09 — Combien d'avis et quelle note moyenne sur les ventes retenues dans le CA ?

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, tables `avis`, `ventes`, `produits` et `retours`, ouvertes en lecture seule (`duckdb -readonly`, DuckDB v1.5.5). Aucune écriture dans `donnees/`.

**La question** — Combien d'avis et quelle note moyenne au total, par catégorie, et selon que la vente a eu un retour ou non, en ne gardant que les ventes retenues dans le CA ?

**La requête**

Le socle des ventes reprend les règles de q01 : dédoublonnage par `vente_id`, statut normalisé et livré, dates de vente en 2024-2025 et dates impossibles exclues. Un avis est retenu s'il concerne l'une de ces ventes. La catégorie provient du produit vendu. « Avec retour » signifie qu'au moins un retour est associé à la vente ; `EXISTS` évite de multiplier les avis en cas de plusieurs lignes de retour.

```sql
WITH source AS (
    SELECT v.vente_id, v.statut, v.date_key, p.categorie,
           row_number() OVER (PARTITION BY v.vente_id ORDER BY v.date_key) AS rang
    FROM ventes v
    LEFT JOIN produits p ON v.produit_key = p.produit_key
),
ventes_propres AS (
    SELECT *
    FROM source
    WHERE rang = 1
      AND lower(strip_accents(trim(statut))) = 'livree'
      AND date_key BETWEEN 20240101 AND 20251231
      AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL
),
avis_retenus AS (
    SELECT a.avis_id, a.vente_id, a.note, v.categorie,
           EXISTS (
               SELECT 1 FROM retours r WHERE r.vente_id = a.vente_id
           ) AS avec_retour
    FROM avis a
    JOIN ventes_propres v USING (vente_id)
)
SELECT CASE WHEN GROUPING(categorie) = 1 THEN 'TOTAL' ELSE categorie END AS categorie,
       count(*) FILTER (WHERE avec_retour) AS avis_avec_retour,
       round(avg(note) FILTER (WHERE avec_retour), 2) AS note_moy_avec_retour,
       count(*) FILTER (WHERE NOT avec_retour) AS avis_sans_retour,
       round(avg(note) FILTER (WHERE NOT avec_retour), 2) AS note_moy_sans_retour,
       count(*) AS avis_total,
       round(avg(note), 2) AS note_moyenne
FROM avis_retenus
GROUP BY ROLLUP (categorie)
ORDER BY GROUPING(categorie), categorie;
```

**Le résultat**

| Catégorie | Avis avec retour | Note moyenne | Avis sans retour | Note moyenne | Avis total | Note moyenne |
|---|---:|---:|---:|---:|---:|---:|
| Accessoires high-tech | 19 | 1,58 | 157 | 4,10 | 176 | 3,82 |
| Beauté | 17 | 1,65 | 207 | 4,12 | 224 | 3,93 |
| Chaussures | 19 | 1,58 | 100 | 4,18 | 119 | 3,76 |
| Cuisine | 5 | 1,60 | 86 | 4,09 | 91 | 3,96 |
| Décoration | 8 | 1,50 | 103 | 4,05 | 111 | 3,86 |
| Fitness | 6 | 1,83 | 68 | 4,29 | 74 | 4,09 |
| Ordinateurs | 3 | 1,33 | 11 | 4,18 | 14 | 3,57 |
| Outdoor | 5 | 1,60 | 55 | 4,13 | 60 | 3,92 |
| Smartphones | 1 | 1,00 | 33 | 4,27 | 34 | 4,18 |
| Vêtements | 46 | 1,85 | 255 | 3,99 | 301 | 3,66 |
| **TOTAL** | **129** | **1,68** | **1 075** | **4,10** | **1 204** | **3,84** |

**La lecture** — Les 1 204 avis liés aux ventes retenues ont une note moyenne de **3,84/5**. Les avis liés à une vente avec retour ont une moyenne de **1,68/5**, contre **4,10/5** sans retour ; cet écart est descriptif et ne prouve pas une causalité.

**La vérification** — Le périmètre comprend 7 998 ventes retenues. Les 1 204 avis retenus ont tous un `avis_id` distinct et concernent 1 204 ventes distinctes ; aucun avis ne porte sur un `produit_key` différent de celui de la vente. Les moyennes par catégorie et les deux groupes de retour redonnent le total de 1 204 avis.

**L'impact** — Aucun fichier source n'a été modifié.
