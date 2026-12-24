# Q10 — Pourquoi le taux de marge baisse-t-il entre 2024 et 2025 ?

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, tables `ventes` et `produits`, ouvertes en lecture seule (`duckdb -readonly`, DuckDB v1.5.5). Aucune écriture dans `donnees/`.

**La question** — Décomposer la variation du taux de marge entre 2024 et 2025 en effet mix (parts du CA de 2025 contre celles de 2024, aux taux de marge de 2024) et effet taux (taux de 2025 contre ceux de 2024, aux parts de CA de 2025).

**La requête**

Le socle applique les règles de q01 : `montant_vente` converti après remplacement des virgules, `vente_id` dédoublonné, statut normalisé et livré, dates valides de 2024-2025. La marge utilise la colonne `marge`. Pour que la contribution mix de chaque catégorie soit lisible, elle est centrée sur le taux global de 2024 ; comme les variations de parts de CA totalisent zéro, la somme reste exactement l'effet mix standard.

```sql
WITH source AS (
    SELECT v.vente_id, v.date_key, v.statut,
           TRY_CAST(replace(trim(v.montant_vente), ',', '.') AS DECIMAL(18,2)) AS ca,
           v.marge, p.categorie,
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
categories AS (
    SELECT categorie,
           sum(ca) FILTER (WHERE date_key < 20250101) AS ca24,
           sum(marge) FILTER (WHERE date_key < 20250101) AS marge24,
           sum(ca) FILTER (WHERE date_key >= 20250101) AS ca25,
           sum(marge) FILTER (WHERE date_key >= 20250101) AS marge25
    FROM ventes_propres
    GROUP BY categorie
),
total AS (
    SELECT sum(ca24) AS ca24, sum(marge24) AS marge24,
           sum(ca25) AS ca25, sum(marge25) AS marge25
    FROM categories
),
effects AS (
    SELECT c.*, t.ca24 AS ca_total24, t.ca25 AS ca_total25,
           c.ca24 / t.ca24 AS part24,
           c.ca25 / t.ca25 AS part25,
           c.marge24 / c.ca24 AS taux24,
           c.marge25 / c.ca25 AS taux25,
           t.marge24 / t.ca24 AS taux_global24,
           t.marge25 / t.ca25 AS taux_global25,
           (c.ca25 / t.ca25 - c.ca24 / t.ca24)
             * (c.marge24 / c.ca24 - t.marge24 / t.ca24) * 100 AS mix_pp,
           (c.ca25 / t.ca25)
             * (c.marge25 / c.ca25 - c.marge24 / c.ca24) * 100 AS taux_pp
    FROM categories c
    CROSS JOIN total t
),
resultats AS (
    SELECT categorie,
           round(ca24, 2) AS ca_2024,
           round(100 * part24, 2) AS part_ca_2024_pct,
           round(100 * taux24, 2) AS taux_marge_2024_pct,
           round(ca25, 2) AS ca_2025,
           round(100 * part25, 2) AS part_ca_2025_pct,
           round(100 * taux25, 2) AS taux_marge_2025_pct,
           round(mix_pp, 3) AS effet_mix_pp,
           round(taux_pp, 3) AS effet_taux_pp
    FROM effects
    UNION ALL
    SELECT 'TOTAL',
           round(max(ca_total24), 2), 100.00,
           round(100 * max(taux_global24), 2),
           round(max(ca_total25), 2), 100.00,
           round(100 * max(taux_global25), 2),
           round(sum(mix_pp), 3), round(sum(taux_pp), 3)
    FROM effects
)
SELECT *
FROM resultats
ORDER BY CASE WHEN categorie = 'TOTAL' THEN 1 ELSE 0 END, categorie;
```

**Le résultat**

| Catégorie | CA 2024 (€) | Part CA 2024 | Taux marge 2024 | CA 2025 (€) | Part CA 2025 | Taux marge 2025 | Effet mix (points) | Effet taux (points) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Accessoires high-tech | 67 874,86 | 17,16 % | 41,66 % | 75 977,36 | 15,87 % | 41,25 % | −0,110 | −0,066 |
| Beauté | 34 137,30 | 8,63 % | 46,26 % | 39 346,95 | 8,22 % | 43,86 % | −0,054 | −0,197 |
| Chaussures | 44 470,04 | 11,24 % | 26,84 % | 62 418,39 | 13,04 % | 28,93 % | −0,112 | +0,272 |
| Cuisine | 31 999,45 | 8,09 % | 33,40 % | 35 696,63 | 7,46 % | 33,52 % | −0,002 | +0,009 |
| Décoration | 24 495,17 | 6,19 % | 37,36 % | 25 421,97 | 5,31 % | 35,17 % | −0,038 | −0,117 |
| Fitness | 19 677,06 | 4,97 % | 20,49 % | 24 438,25 | 5,11 % | 23,57 % | −0,017 | +0,157 |
| Ordinateurs | 26 866,02 | 6,79 % | 19,40 % | 55 062,65 | 11,50 % | 16,53 % | −0,644 | −0,330 |
| Outdoor | 27 840,25 | 7,04 % | 34,28 % | 26 172,91 | 5,47 % | 33,95 % | −0,019 | −0,018 |
| Smartphones | 68 889,57 | 17,41 % | 17,37 % | 74 582,10 | 15,58 % | 18,70 % | +0,288 | +0,207 |
| Vêtements | 49 338,78 | 12,47 % | 49,08 % | 59 534,45 | 12,44 % | 48,90 % | −0,005 | −0,023 |
| **TOTAL** | **395 588,50** | **100,00 %** | **33,07 %** | **478 651,66** | **100,00 %** | **32,25 %** | **−0,714** | **−0,105** |

**La lecture** — Le taux baisse de **33,07 % à 32,25 %**, soit **−0,82 point**. L'effet mix explique **−0,714 point** (environ 87 % de la baisse) et l'effet taux **−0,105 point** (environ 13 %). Le principal facteur est la catégorie Ordinateurs : sa part du CA progresse de 6,79 % à 11,50 %, alors que son taux de marge passe de 19,40 % à 16,53 %. La baisse des taux en Beauté et Décoration contribue aussi à l'effet taux négatif ; les hausses en Chaussures, Fitness et Smartphones le compensent partiellement.

**La vérification** — La base contient 3 672 lignes retenues en 2024 (CA 395 588,50 €, marge 130 812,69 €) et 4 326 en 2025 (CA 478 651,66 €, marge 154 359,75 €). Les sommes par catégorie redonnent les totaux annuels. Contrôle de décomposition : −0,714 + (−0,105) = −0,819 point, soit la variation non arrondie des taux annuels (−0,82 point à deux décimales).

**L'impact** — Aucun fichier source n'a été modifié.
