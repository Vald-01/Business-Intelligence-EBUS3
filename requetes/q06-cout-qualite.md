# Q06 — Combien coûtent les retours, par motif et par catégorie, et quelle part du CA représentent-ils ?

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, tables `ventes`, `retours` et `produits`, ouverte en lecture seule (`duckdb -readonly`, DuckDB v1.5.5). Aucune écriture dans `donnees/`.

**La question** — Combien coûtent les retours (montant remboursé + coût de traitement), par motif et par catégorie de produit, et quelle part du CA cela représente-t-il ?

**La requête**

Règles de `contexte.md` appliquées :

- **Côté `ventes`**, comme dans q01 à q05 :
  - virgules remplacées par des points ;
  - doublons de `vente_id` retirés ;
  - statut uniformisé, seul `livree` est gardé ;
  - période 2024-2025 ;
  - dates impossibles exclues.
- **Côté `retours`** : on garde les retours qui portent sur une vente de la période. Le filtre se fait **sur la date de la vente**, pas sur la date du retour.
- **Jointure** : elle se fait sur les ventes **dédoublonnées et filtrées**, avec 1 `vente_id` = 1 ligne, ce qui évite tout double comptage.

```sql
-- Ventes « propres » avec leur catégorie
CREATE TEMP VIEW ventes_propres AS
WITH source AS (
    SELECT v.vente_id, v.date_key, v.statut, p.categorie,
           TRY_CAST(replace(trim(v.montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM ventes v
    LEFT JOIN produits p ON v.produit_key = p.produit_key
    QUALIFY row_number() OVER (PARTITION BY v.vente_id ORDER BY v.date_key) = 1
)
SELECT * FROM source
WHERE lower(strip_accents(trim(statut))) = 'livree'
  AND date_key BETWEEN 20240101 AND 20251231
  AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL;

-- Retours portant sur une vente retenue
CREATE TEMP VIEW retours_retenus AS
SELECT r.retour_id, trim(r.motif) AS motif, r.montant_rembourse, r.cout_traitement, v.categorie, v.montant
FROM retours r
JOIN ventes_propres v USING (vente_id);

-- A. Par motif
SELECT coalesce(motif, 'TOTAL') AS motif, count(*) AS retours,
       round(sum(montant_rembourse), 2) AS rembourse,
       round(sum(cout_traitement), 2)   AS traitement,
       round(sum(montant_rembourse + cout_traitement), 2) AS cout_total,
       round(100 * sum(montant_rembourse + cout_traitement)
                 / (SELECT sum(montant) FROM ventes_propres), 2) AS pct_ca_total
FROM retours_retenus
GROUP BY ROLLUP (motif)
ORDER BY motif IS NULL, cout_total DESC;

-- B. Par catégorie, rapporté au CA de la catégorie
WITH ca AS (SELECT categorie, sum(montant) AS ca, count(*) AS lignes
            FROM ventes_propres GROUP BY ROLLUP (categorie))
SELECT coalesce(ca.categorie, 'TOTAL') AS categorie, count(r.retour_id) AS retours,
       round(100.0 * count(r.retour_id) / ca.lignes, 1) AS taux_retour_lignes_pct,
       round(sum(r.montant_rembourse), 2) AS rembourse,
       round(sum(r.cout_traitement), 2)   AS traitement,
       round(sum(r.montant_rembourse + r.cout_traitement), 2) AS cout_total,
       round(ca.ca, 2) AS ca_categorie,
       round(100 * sum(r.montant_rembourse + r.cout_traitement) / ca.ca, 2) AS pct_ca_categorie
FROM ca
LEFT JOIN retours_retenus r ON r.categorie = ca.categorie OR ca.categorie IS NULL
GROUP BY ca.categorie, ca.ca, ca.lignes
ORDER BY ca.categorie IS NULL, cout_total DESC;
```

**Le résultat**

*A. Par motif*

| Motif | Retours | Remboursé (€) | Traitement (€) | Coût total (€) | % du CA total |
|---|---:|---:|---:|---:|---:|
| changement_d_avis | 308 | 23 484,79 | 2 023,70 | 25 508,49 | 2,92 % |
| produit_defectueux | 126 | 22 527,92 | 841,59 | 23 369,51 | 2,67 % |
| ne_correspond_pas | 189 | 14 000,05 | 1 203,91 | 15 203,96 | 1,74 % |
| taille_inadaptee | 148 | 10 242,22 | 947,97 | 11 190,19 | 1,28 % |
| erreur_de_commande | 40 | 8 379,33 | 254,11 | 8 633,44 | 0,99 % |
| livraison_en_retard | 40 | 3 745,87 | 254,28 | 4 000,15 | 0,46 % |
| **Total** | **851** | **82 380,18** | **5 525,56** | **87 905,74** | **10,06 %** |

*B. Par catégorie*

| Catégorie | Retours | Taux de retour (lignes) | Remboursé (€) | Traitement (€) | Coût total (€) | CA de la catégorie (€) | % du CA de la catégorie |
|---|---:|---:|---:|---:|---:|---:|---:|
| Accessoires high-tech | 183 | 14,6 % | 19 014,62 | 1 209,58 | 20 224,20 | 143 852,22 | 14,06 % |
| Ordinateurs | 14 | 17,5 % | 15 873,75 | 95,14 | 15 968,89 | 81 928,67 | **19,49 %** |
| Chaussures | 129 | 15,0 % | 13 266,15 | 847,95 | 14 114,10 | 106 888,43 | 13,20 % |
| Vêtements | 253 | 13,1 % | 12 341,56 | 1 631,07 | 13 972,63 | 108 873,23 | 12,83 % |
| Outdoor | 38 | 10,6 % | 5 916,96 | 244,17 | 6 161,13 | 54 013,16 | 11,41 % |
| Fitness | 53 | 10,3 % | 4 582,45 | 335,84 | 4 918,29 | 44 115,31 | 11,15 % |
| Beauté | 82 | 5,7 % | 3 774,46 | 515,12 | 4 289,58 | 73 484,25 | 5,84 % |
| Décoration | 56 | 8,1 % | 3 183,06 | 368,81 | 3 551,87 | 49 917,14 | 7,12 % |
| Cuisine | 39 | 5,8 % | 3 003,08 | 251,74 | 3 254,82 | 67 696,08 | 4,81 % |
| Smartphones | 4 | 2,0 % | 1 424,09 | 26,14 | 1 450,23 | 143 471,67 | 1,01 % |
| **Total** | **851** | **10,6 %** | **82 380,18** | **5 525,56** | **87 905,74** | **874 240,16** | **10,06 %** |

**La lecture**

- **Les retours représentent 87 905,74 €, soit 10,06 % du CA.** Ce total additionne deux montants de nature différente :
  - **le montant remboursé : 82 380,18 €, soit 9,42 % du CA.** C'est du CA rendu au client, mais pas une perte sèche, puisque le produit revient ;
  - **le coût de traitement : 5 525,56 €, soit 0,63 % du CA.** C'est une **perte certaine**, dépensée quoi qu'il arrive au produit.
- **On ne peut pas calculer la marge réellement perdue avec nos données.** Aucun fichier n'indique si le produit retourné est remis en vente, à quel prix, ou s'il est mis au rebut. Or la perte réelle va du seul coût de traitement (produit revendu au même prix) jusqu'au remboursement plus le traitement (produit détruit).
- **« Changement d'avis » et « produit défectueux » pèsent plus de la moitié du coût.**
- **Les Ordinateurs perdent 19,5 % de leur CA en retours** : ils avaient déjà le plus faible taux de marge en q03 (17,5 %).
- **Les Smartphones sont presque épargnés** (1 %).

**La vérification**

1. **Pas de double comptage** : 851 retours retenus = 851 `retour_id` distincts. Dans `retours`, 863 retours portent sur 863 `vente_id` distincts, et aucun retour ne pointe vers une vente introuvable.
2. **Raccord du CA** : le CA du périmètre vaut **874 240,16 €**, comme en q01. La somme des catégories et celle des motifs redonnent le total.
3. **Cohérence des montants** :
   - aucun retour n'a une quantité retournée supérieure à la quantité vendue ;
   - aucun remboursement ne dépasse le `montant_vente` ;
   - aucune valeur n'est vide ou négative ;
   - les 6 motifs sont écrits sans variante.
4. **Délai de retour** : sur les 851 retours retenus, il va de 3 à 21 jours après la vente. **Aucun retour n'est daté avant sa vente.**

**L'impact**

| Méthode | Lignes | Coût des retours (€) |
|---|---:|---:|
| ❌ Jointure sur `ventes` brute, sans filtre | 880 | 92 019,24 |
| Tous les retours, sans jointure | 863 | 89 062,55 |
| ✅ Retours sur les ventes retenues | 851 | **87 905,74** |

- **Doublons** : 17 retours portent sur une vente en double. Joints à `ventes` brute, ils sont comptés deux fois, ce qui ajoute **+2 956,69 €**.
- **Filtres de période et de dates** : ils écartent **12 retours (1 156,81 €)** :
  - 3 portent sur une vente hors période (2 au 15/11/2023, 1 au 15/01/2026) ;
  - 9 portent sur une vente à date impossible.
- **Écart total** avec la méthode naïve : **−4 113,50 €**.

**Retours datés avant la vente — 1 cas sur le fichier entier, 0 dans le périmètre retenu.**

- Le seul cas mesurable est le retour 512, sur la vente 5170. La vente est datée du **15/01/2026**, le retour du **29/01/2025**, un an plus tôt. Il est exclu par la règle de période.
- 9 autres retours portent sur une vente à date impossible : leur date ne peut pas être comparée. Plusieurs semblent eux aussi incohérents : par exemple, le retour 403 est daté du 11/02/2024 pour une vente au « 31/06/2025 ».

**Point d'attention — `acquisition` donne probablement la vraie date (suite de q05).** Pour les 12 retours exclus, la date de retour tombe **toujours 3 à 21 jours après la date de la commande dans `acquisition`**. C'est exactement le délai observé sur les retours retenus. Par exemple, pour le retour 512, la commande est datée du 18/01/2025 dans `acquisition`, et le retour du 29/01/2025. Ce constat renforce l'hypothèse que les dates anormales de `ventes` sont des erreurs de saisie, et que `acquisition` contient la bonne date. Ce n'est pas appliqué ici, car `contexte.md` impose d'exclure ces lignes : **à faire trancher**.

**Suite donnée :** le groupe a décidé de ne pas utiliser la date d'`acquisition` : on ne peut pas prouver qu'elle est juste, et l'effet reste faible. Les lignes à date anormale restent exclues, comme le prévoient les règles « Période d'analyse » et « Dates impossibles ». C'est écrit dans `contexte.md`, section « Ce que nous ne savons pas », point « La vraie date des lignes exclues », comme piste d'amélioration.
