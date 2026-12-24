# Q03 — Quelles catégories et quels produits rapportent le plus de CA et de marge (2024-2025) ?

**Source** — CSV en direct : `FROM 'donnees/ventes.csv'` joint en `LEFT JOIN` à `'donnees/produits.csv'` sur `produit_key`. La base DuckDB n'a pas été utilisée. Exécution avec DuckDB v1.5.5 (CLI), sans écrire dans `donnees/`.

**La question** — Quelles catégories de produits apportent le plus de CA et de marge, avec quel taux de marge (marge ÷ CA) ? Quels sont les 5 produits qui dégagent le plus de marge ?

**La requête**

Les règles de `contexte.md` sont appliquées comme dans q01 et q02 :
- virgules remplacées par des points dans `montant_vente` ;
- doublons de `vente_id` retirés ;
- statut uniformisé, seul `livree` est gardé ;
- période 20240101 → 20251231 ;
- dates impossibles exclues ;
- commandes partielles traitées ligne par ligne.

La marge est la colonne `marge`, qui correspond bien à `montant_vente − cout_total` (contrôlé dans q02).

```sql
-- Socle commun : lignes de vente « propres », lues directement dans les CSV
CREATE TEMP VIEW ventes_propres AS
WITH source AS (
    SELECT
        v.vente_id, v.commande_id, v.date_key, v.statut, v.marge, v.remise,
        p.produit_key, p.nom AS produit, p.categorie,
        TRY_CAST(replace(trim(v.montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM 'donnees/ventes.csv' v
    LEFT JOIN 'donnees/produits.csv' p ON v.produit_key = p.produit_key
    QUALIFY row_number() OVER (PARTITION BY v.vente_id ORDER BY v.date_key) = 1
)
SELECT * FROM source
WHERE lower(strip_accents(trim(statut))) = 'livree'
  AND date_key BETWEEN 20240101 AND 20251231
  AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL;

-- A. CA, marge et taux de marge par catégorie (+ total)
SELECT coalesce(categorie, 'TOTAL') AS categorie,
       count(*)                                                                  AS lignes,
       round(sum(montant), 2)                                                    AS ca,
       round(100 * sum(montant) / (SELECT sum(montant) FROM ventes_propres), 1)  AS part_ca_pct,
       round(sum(marge), 2)                                                      AS marge,
       round(100 * sum(marge) / (SELECT sum(marge) FROM ventes_propres), 1)      AS part_marge_pct,
       round(100 * sum(marge) / sum(montant), 1)                                 AS taux_marge_pct
FROM ventes_propres
GROUP BY ROLLUP (categorie)
ORDER BY categorie = 'TOTAL', marge DESC;

-- B. Top produits par marge (rank() pour ne pas couper un ex æquo)
SELECT rank() OVER (ORDER BY sum(marge) DESC) AS rang, produit, categorie,
       count(*)                                    AS lignes,
       round(sum(montant), 2)                      AS ca,
       round(sum(marge), 2)                        AS marge,
       round(100 * sum(marge) / sum(montant), 1)   AS taux_marge_pct
FROM ventes_propres
GROUP BY produit_key, produit, categorie
QUALIFY rang <= 5
ORDER BY rang;
```

**Le résultat**

*A. Par catégorie, triées par marge*

| Catégorie | Lignes | CA (€) | Part du CA | Marge (€) | Part de la marge | Taux de marge |
|---|---:|---:|---:|---:|---:|---:|
| Accessoires high-tech | 1 250 | 143 852,22 | 16,5 % | 59 617,86 | 20,9 % | 41,4 % |
| Vêtements | 1 936 | 108 873,23 | 12,5 % | 53 327,06 | 18,7 % | 49,0 % |
| Beauté | 1 429 | 73 484,25 | 8,4 % | 33 049,74 | 11,6 % | 45,0 % |
| Chaussures | 860 | 106 888,43 | 12,2 % | 29 991,44 | 10,5 % | 28,1 % |
| Smartphones | 199 | 143 471,67 | 16,4 % | 25 907,62 | 9,1 % | 18,1 % |
| Cuisine | 677 | 67 696,08 | 7,7 % | 22 651,43 | 7,9 % | 33,5 % |
| Outdoor | 360 | 54 013,16 | 6,2 % | 18 429,81 | 6,5 % | 34,1 % |
| Décoration | 692 | 49 917,14 | 5,7 % | 18 091,34 | 6,3 % | 36,2 % |
| Ordinateurs | 80 | 81 928,67 | 9,4 % | 14 314,29 | 5,0 % | 17,5 % |
| Fitness | 515 | 44 115,31 | 5,0 % | 9 791,85 | 3,4 % | 22,2 % |
| **Total** | **7 998** | **874 240,16** | **100 %** | **285 172,44** | **100 %** | **32,6 %** |

*B. Top 5 des produits par marge*

| Rang | Produit | Catégorie | Lignes | CA (€) | Marge (€) | Taux de marge |
|---:|---|---|---:|---:|---:|---:|
| 1 | T-shirt | Vêtements | 179 | 19 264,71 | 11 113,71 | 57,7 % |
| 2 | Chargeur Pro | Accessoires high-tech | 140 | 23 699,09 | 10 902,77 | 46,0 % |
| 3 | Souris Pro | Accessoires high-tech | 134 | 23 440,40 | 10 036,88 | 42,8 % |
| 4 | Veste Pro | Vêtements | 199 | 16 730,31 | 8 690,52 | 51,9 % |
| 5 | Écouteurs Pro | Accessoires high-tech | 113 | 16 293,42 | 8 557,44 | 52,5 % |

Les 5 produits du top totalisent 49 301,32 € de marge, soit 17,3 % de la marge totale. Le n° 6 (Parfum, 8 064,83 €) est nettement derrière, sans ex æquo.

**La lecture**
- **Accessoires high-tech** : catégorie n° 1 à la fois en CA et en marge (20,9 % de la marge).
- **Smartphones** : presque autant de CA (16,4 %), mais un taux de marge de seulement 18,1 %.
- **Ordinateurs** : même profil, avec un taux de 17,5 %.
- **Vêtements et Beauté** : CA moyen, mais les meilleurs taux (49 % et 45 %).

Classer les catégories par CA ou par marge ne donne donc pas le même ordre. Le top 5 produits est dominé par des petits articles à forte marge, et aucun smartphone ni ordinateur n'y figure.

**La vérification**

1. **Raccord avec q01 et q02** : 7 998 lignes, **874 240,16 €** de CA et 285 172,44 € de marge. Ce sont les mêmes chiffres qu'en q02, au centime.
2. **Jointure produits** : `produits.csv` contient 100 produits, avec 100 `produit_key` uniques et 100 noms uniques. Aucune vente n'a de `produit_key` introuvable dans `produits.csv`, ni de catégorie vide. Le `LEFT JOIN` ne perd et ne duplique donc aucune ligne. Il y a 10 catégories, sans variante de casse ni d'espace.
3. **Additivité** : la somme des catégories redonne le total (vérifié avec `ROLLUP`).

**L'impact**

| Scénario | CA (€) | Marge (€) | Taux de marge |
|---|---:|---:|---:|
| Naïf : toutes lignes, sans aucune règle | 954 007,24 | 312 318,03 | 32,7 % |
| **Retenu** | **874 240,16** | **285 172,44** | **32,6 %** |

Les règles retirent 27 145,59 € de marge (−8,7 %). Elles ne changent ni le taux global ni l'ordre du top 5 : les 5 mêmes produits arrivent dans le même ordre, mais avec des montants gonflés en version naïve (T-shirt : 12 347,50 € au lieu de 11 113,71 €).

**Points d'attention**

- **704 lignes vendues à perte** (−13 642,73 € de marge cumulée), présentes dans toutes les catégories sauf Vêtements. Elles sont fréquentes en Beauté (19,9 % des lignes) et en Ordinateurs (18,8 %), et pèsent le plus en Chaussures (−3 090,96 €). Calculée sur la colonne brute, la remise moyenne y semble plus forte (0,65 contre 0,30), mais cette moyenne est biaisée par l'anomalie ci-dessous. Une fois la remise normalisée, l'écart est de 0,178 contre 0,113, et les pertes se concentrent sur les fortes remises. Requêtes et chiffres détaillés : blocs C, D et E ci-dessous.
- **Anomalie sur `remise` — règle absente de `contexte.md`.** Sur les 8 607 lignes dédoublonnées :
  - 4 445 lignes ont un taux entre 0,05 et 0,4 ;
  - **86 lignes ont une remise saisie en pourcentage** (5,5 à 37,4) ;
  - les autres n'ont pas de remise.

  Sur ces 86 lignes, `montant_vente` vaut bien `montant_brut × (1 − remise/100)` : **le CA et la marge ne sont pas affectés**. En revanche, toute moyenne ou analyse portant sur `remise` est faussée tant qu'on ne divise pas ces valeurs par 100. Règle à ajouter dans `contexte.md`, par exemple : « si `remise` > 1, c'est un pourcentage : diviser par 100 ».

  **Suite donnée :** le groupe a adopté la règle : pour toute analyse des remises, on divise par 100 les valeurs supérieures à 1 ; le CA et la marge ne changent pas. C'est écrit dans `contexte.md`, section « Les règles du métier », règle « Colonne remise », et dans « Anomalie 5 : Remise saisie tantôt en taux, tantôt en pourcentage ».

---

## Requêtes des points d'attention

Les chiffres des deux points ci-dessus sont produits par les requêtes suivantes, exécutées sur les CSV (DuckDB v1.5.5). Elles réutilisent la vue `ventes_propres` du début du fichier, sauf le bloc D, qui porte sur les 8 607 lignes dédoublonnées, quel que soit leur statut.

*C. Ventes à perte, par catégorie*

```sql
SELECT coalesce(categorie, 'TOTAL') AS categorie,
       count(*)                                              AS lignes,
       count(*) FILTER (WHERE marge < 0)                     AS lignes_a_perte,
       round(100.0 * count(*) FILTER (WHERE marge < 0) / count(*), 1) AS pct_lignes,
       round(sum(marge) FILTER (WHERE marge < 0), 2)         AS marge_perdue
FROM ventes_propres
GROUP BY ROLLUP (categorie)
ORDER BY categorie IS NULL DESC, marge_perdue;
```

| Catégorie | Lignes | Lignes à perte | % des lignes | Marge des lignes à perte (€) |
|---|---:|---:|---:|---:|
| **Total** | **7 998** | **704** | **8,8 %** | **−13 642,73** |
| Chaussures | 860 | 125 | 14,5 % | −3 090,96 |
| Beauté | 1 429 | 284 | 19,9 % | −2 726,98 |
| Smartphones | 199 | 33 | 16,6 % | −2 536,24 |
| Fitness | 515 | 56 | 10,9 % | −1 821,97 |
| Ordinateurs | 80 | 15 | 18,8 % | −1 193,10 |
| Cuisine | 677 | 36 | 5,3 % | −1 033,12 |
| Accessoires high-tech | 1 250 | 121 | 9,7 % | −787,83 |
| Décoration | 692 | 29 | 4,2 % | −426,64 |
| Outdoor | 360 | 5 | 1,4 % | −25,89 |
| Vêtements | 1 936 | 0 | 0,0 % | — |

*D. Anomalie sur `remise` (8 607 lignes dédoublonnées)*

```sql
WITH d AS (
    SELECT * FROM 'donnees/ventes.csv'
    QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
)
SELECT count(*)                                         AS lignes,
       count(*) FILTER (WHERE remise = 0)               AS sans_remise,
       count(*) FILTER (WHERE remise > 0 AND remise <= 1) AS remise_en_taux,
       min(remise) FILTER (WHERE remise > 0 AND remise <= 1) AS taux_min,
       max(remise) FILTER (WHERE remise > 0 AND remise <= 1) AS taux_max,
       count(*) FILTER (WHERE remise > 1)               AS remise_en_pourcentage,
       min(remise) FILTER (WHERE remise > 1)            AS pct_min,
       max(remise) FILTER (WHERE remise > 1)            AS pct_max,
       -- montant_vente est-il bien calculé avec remise / 100 sur ces lignes ?
       round(max(abs(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)
                     - montant_brut * (1 - remise / 100))) FILTER (WHERE remise > 1), 3) AS ecart_max
FROM d;
```

| Lignes | Sans remise | Remise en taux | Plage | Remise en pourcentage | Plage | Écart max. sur `montant_vente` |
|---:|---:|---:|---|---:|---|---:|
| 8 607 | 4 076 | 4 445 | 0,05 → 0,40 | **86** | 5,5 → 37,4 | 0,005 € |

Sur les 8 779 lignes brutes, on compte 87 remises en pourcentage : 1 doublon en plus. L'écart maximal de 0,005 € est un arrondi. Sur ces 86 lignes, `montant_vente` vaut bien `montant_brut × (1 − remise/100)` : le CA et la marge ne sont pas touchés.

*E. Marge selon la remise (remise normalisée : divisée par 100 si elle est supérieure à 1)*

```sql
WITH x AS (
    SELECT *, CASE WHEN remise > 1 THEN remise / 100 ELSE remise END AS remise_taux
    FROM ventes_propres
)
SELECT CASE WHEN remise_taux = 0    THEN '0. sans remise'
            WHEN remise_taux < 0.10 THEN '1. moins de 10 %'
            WHEN remise_taux < 0.20 THEN '2. 10 à 20 %'
            WHEN remise_taux < 0.30 THEN '3. 20 à 30 %'
            ELSE                         '4. 30 % et plus' END AS tranche,
       count(*)                                        AS lignes,
       round(sum(montant), 2)                          AS ca,
       round(sum(marge), 2)                            AS marge,
       round(100 * sum(marge) / sum(montant), 1)       AS taux_marge_pct,
       count(*) FILTER (WHERE marge < 0)               AS lignes_a_perte,
       round(sum(marge) FILTER (WHERE marge < 0), 2)   AS marge_des_pertes
FROM x
GROUP BY ROLLUP (tranche)
ORDER BY tranche NULLS LAST;

-- Remise moyenne des lignes à perte et des autres, brute puis normalisée
SELECT round(avg(remise) FILTER (WHERE marge < 0), 3)  AS brute_perte,
       round(avg(remise) FILTER (WHERE marge >= 0), 3) AS brute_autres,
       round(avg(CASE WHEN remise > 1 THEN remise / 100 ELSE remise END) FILTER (WHERE marge < 0), 3)  AS normalisee_perte,
       round(avg(CASE WHEN remise > 1 THEN remise / 100 ELSE remise END) FILTER (WHERE marge >= 0), 3) AS normalisee_autres
FROM ventes_propres;
```

| Tranche de remise | Lignes | CA (€) | Marge (€) | Taux de marge | Lignes à perte | Marge des lignes à perte (€) |
|---|---:|---:|---:|---:|---:|---:|
| Sans remise | 3 797 | 460 844,44 | 189 303,43 | **41,1 %** | 184 | −694,45 |
| Moins de 10 % | 594 | 71 090,79 | 24 863,96 | 35,0 % | 52 | −386,36 |
| 10 à 20 % | 1 214 | 137 879,86 | 39 045,02 | 28,3 % | 153 | −1 984,57 |
| 20 à 30 % | 1 160 | 97 099,80 | 23 359,01 | 24,1 % | 124 | −2 377,67 |
| 30 % et plus | 1 233 | 107 325,27 | 8 601,02 | **8,0 %** | 191 | **−8 199,68** |
| **Total** | **7 998** | **874 240,16** | **285 172,44** | **32,6 %** | **704** | **−13 642,73** |

Remise moyenne des lignes à perte : 0,647 en brut et **0,178 une fois normalisée**, contre 0,296 et **0,113** pour les autres lignes.

**Lecture** :
- Le taux de marge baisse à chaque tranche de remise : 41,1 % sans remise, 8,0 % à partir de 30 %.
- Les lignes sans remise ne pèsent que 694,45 € des 13 642,73 € de pertes (5 %). Les lignes à 30 % de remise et plus en pèsent 8 199,68 € (60 %).
- Les remises sont donc la piste principale pour expliquer les ventes à perte. Les données ne disent pas si ces remises étaient voulues (promotions) ou non.

**Vérification** : les tranches redonnent les totaux du bloc A (7 998 lignes, 874 240,16 € de CA, 285 172,44 € de marge) et du bloc C (704 lignes, −13 642,73 €).
