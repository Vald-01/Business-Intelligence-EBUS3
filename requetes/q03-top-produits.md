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
        v.vente_id, v.commande_id, v.date_key, v.statut, v.marge,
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

- **704 lignes vendues à perte** (−13 642,73 € de marge cumulée), présentes dans toutes les catégories sauf Vêtements. Elles sont fréquentes en Beauté (19,9 % des lignes) et en Ordinateurs (18,8 %), et pèsent le plus en Chaussures (−3 090,96 €). La remise moyenne y est plus forte (0,65 contre 0,30), mais cette moyenne est biaisée par l'anomalie ci-dessous. La cause n'a pas été analysée.
- **Anomalie sur `remise` — règle absente de `contexte.md`.** Sur les 8 607 lignes dédoublonnées :
  - 4 445 lignes ont un taux entre 0,05 et 0,4 ;
  - **86 lignes ont une remise saisie en pourcentage** (5,5 à 37,4) ;
  - les autres n'ont pas de remise.

  Sur ces 86 lignes, `montant_vente` vaut bien `montant_brut × (1 − remise/100)` : **le CA et la marge ne sont pas affectés**. En revanche, toute moyenne ou analyse portant sur `remise` est faussée tant qu'on ne divise pas ces valeurs par 100. Règle à ajouter dans `contexte.md`, par exemple : « si `remise` > 1, c'est un pourcentage : diviser par 100 ».

  **Suite donnée :** le groupe a adopté la règle : pour toute analyse des remises, on divise par 100 les valeurs supérieures à 1 ; le CA et la marge ne changent pas. C'est écrit dans `contexte.md`, section « Les règles du métier », règle « Colonne remise », et dans « Anomalie 5 : Remise saisie tantôt en taux, tantôt en pourcentage ».
