# Q08 — Vérifications complémentaires demandées par le challenger

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, tables `ventes`, `produits`, `acquisition`, `retours` et `trafic`, ouverte en lecture seule (`duckdb -readonly`, DuckDB v1.5.5). Aucune écriture dans `donnees/`.

**La question** — Ce fichier calcule les chiffres utilisés dans le rapport, ou demandés par le challenger, qui n'apparaissaient dans aucun fichier de requête :
- **A.** la marge et la rentabilité par source d'acquisition ;
- **B.** les motifs des retours d'ordinateurs ;
- **C.** les chiffres dérivés cités dans le rapport ;
- **D.** le poids du client 9999 dans le périmètre du CA.

**La requête**

Toutes les requêtes partent du même socle. Les règles de `contexte.md` sont appliquées comme dans q01 à q07 :
- virgules remplacées par des points ;
- doublons de `vente_id` retirés ;
- statut uniformisé, seul `livree` est gardé ;
- période 2024-2025 ;
- dates impossibles exclues ;
- commandes partielles traitées ligne par ligne.

```sql
CREATE TEMP VIEW ventes_propres AS
WITH source AS (
    SELECT v.vente_id, v.commande_id, v.client_key, v.date_key, v.statut, v.marge, p.categorie,
           TRY_CAST(replace(trim(v.montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM ventes v
    LEFT JOIN produits p ON v.produit_key = p.produit_key
    QUALIFY row_number() OVER (PARTITION BY v.vente_id ORDER BY v.date_key) = 1
)
SELECT * FROM source
WHERE lower(strip_accents(trim(statut))) = 'livree'
  AND date_key BETWEEN 20240101 AND 20251231
  AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL;
```

---

## A. Marge et coût d'acquisition par source

Même méthode que q05 : les ventes sont agrégées par commande **avant** la jointure. On part d'`acquisition` avec un `LEFT JOIN`, pour garder le coût des commandes annulées.

```sql
WITH cmd AS (
    SELECT commande_id, sum(montant) AS ca, sum(marge) AS marge
    FROM ventes_propres GROUP BY commande_id
),
acq AS (
    SELECT commande_id, trim(lower(source)) AS source, cout_acquisition
    FROM acquisition WHERE date_key BETWEEN 20240101 AND 20251231
)
SELECT coalesce(a.source, 'TOTAL') AS source,
       round(sum(coalesce(c.ca, 0)), 2)                                    AS ca,
       round(sum(coalesce(c.marge, 0)), 2)                                 AS marge,
       round(100 * sum(coalesce(c.marge, 0)) / sum(coalesce(c.ca, 0)), 1)  AS taux_marge_pct,
       round(sum(a.cout_acquisition), 2)                                   AS cout_acquisition,
       round(sum(coalesce(c.marge, 0)) - sum(a.cout_acquisition), 2)       AS marge_moins_cout,
       round(100 * sum(a.cout_acquisition) / sum(coalesce(c.marge, 0)), 1) AS part_marge_consommee_pct
FROM acq a LEFT JOIN cmd c USING (commande_id)
GROUP BY ROLLUP (a.source)
ORDER BY a.source IS NULL, part_marge_consommee_pct DESC;
```

| Source | CA (€) | Marge (€) | Taux de marge | Coût d'acquisition (€) | Marge − coût d'acquisition (€) | Part de la marge consommée par l'acquisition |
|---|---:|---:|---:|---:|---:|---:|
| paid_search | 194 372,69 | 63 731,91 | 32,8 % | 25 954,86 | 37 777,05 | **40,7 %** |
| affiliation | 45 258,09 | 14 913,58 | 33,0 % | 3 791,46 | 11 122,12 | 25,4 % |
| social | 82 573,25 | 29 816,53 | 36,1 % | 2 367,51 | 27 449,02 | 7,9 % |
| email | 255 054,40 | 81 584,32 | 32,0 % | 151,68 | 81 432,64 | 0,2 % |
| direct | 148 818,49 | 45 141,96 | 30,3 % | 0,00 | 45 141,96 | 0,0 % |
| organique | 148 163,24 | 49 984,14 | 33,7 % | 0,00 | 49 984,14 | 0,0 % |
| **Total** | **874 240,16** | **285 172,44** | **32,6 %** | **32 265,51** | **252 906,93** | **11,3 %** |

**La lecture**

- **Le paid search reste rentable.** Après son coût d'acquisition, il dégage encore **37 777 € de marge**, même si l'acquisition consomme 40,7 % de sa marge.
- **Son taux de marge (32,8 %) est dans la moyenne.** La rentabilité plus faible du paid search vient donc entièrement de son coût d'acquisition, pas des produits vendus.
- **Conséquence pour la recommandation 1 :** réduire le paid search ferait perdre de la marge, sauf si ces commandes se reportent sur d'autres sources. Les données ne permettent pas de le mesurer.

---

## B. Motifs des retours d'ordinateurs

Même périmètre que q06 : retours rattachés aux ventes retenues.

```sql
WITH r AS (
    SELECT trim(r.motif) AS motif, r.montant_rembourse, r.cout_traitement
    FROM retours r JOIN ventes_propres v USING (vente_id)
    WHERE v.categorie = 'Ordinateurs'
)
SELECT coalesce(motif, 'TOTAL') AS motif, count(*) AS retours,
       round(sum(montant_rembourse), 2) AS rembourse,
       round(sum(cout_traitement), 2)   AS traitement,
       round(sum(montant_rembourse + cout_traitement), 2) AS cout_total
FROM r
GROUP BY ROLLUP (motif)
ORDER BY motif IS NULL, retours DESC, cout_total DESC;
```

| Motif | Retours | Remboursé (€) | Traitement (€) | Total (€) |
|---|---:|---:|---:|---:|
| produit_defectueux | 8 | 10 026,16 | 59,67 | 10 085,83 |
| erreur_de_commande | 6 | 5 847,59 | 35,47 | 5 883,06 |
| **Total** | **14** | **15 873,75** | **95,14** | **15 968,89** |

**La lecture**

- **Les ordinateurs ne connaissent que deux motifs de retour.**
  - **« Produit défectueux » : 8 retours, soit 63 % du montant.** Ce motif relève bien du fournisseur.
  - **« Erreur de commande » : 6 retours, soit 37 %.** Ce motif ne relève pas du fournisseur : l'erreur vient du client ou de PixelShop (fiche produit, conseil…).
- **Le volume reste très faible : 14 retours.** Un ou deux retours de plus suffiraient à changer les proportions.
- **Rapportés au CA des Ordinateurs (81 928,67 €, q06)**, les produits défectueux pèsent **12,3 %** et les erreurs de commande **7,2 %**, soit 19,5 % au total, comme en q06. Supprimer les seules erreurs de commande laisserait donc le taux au-dessus de la moyenne du catalogue (10,06 %, q06).

```sql
SELECT trim(r.motif) AS motif,
       round(100 * sum(r.montant_rembourse + r.cout_traitement)
             / (SELECT sum(montant) FROM ventes_propres WHERE categorie = 'Ordinateurs'), 1) AS pct_ca_ordinateurs
FROM retours r JOIN ventes_propres v USING (vente_id)
WHERE v.categorie = 'Ordinateurs'
GROUP BY ROLLUP (1) ORDER BY 1 NULLS LAST;
```

---

## C. Chiffres dérivés cités dans le rapport

```sql
-- C1. Smartphones + Ordinateurs
SELECT round(100 * sum(montant) FILTER (WHERE categorie IN ('Smartphones','Ordinateurs')) / sum(montant), 1) AS part_ca_pct,
       round(100 * sum(marge)   FILTER (WHERE categorie IN ('Smartphones','Ordinateurs')) / sum(marge), 1)   AS part_marge_pct,
       round(sum(montant) FILTER (WHERE categorie IN ('Smartphones','Ordinateurs')), 2) AS ca,
       round(sum(marge)   FILTER (WHERE categorie IN ('Smartphones','Ordinateurs')), 2) AS marge
FROM ventes_propres;

-- C2. Part du coût et part du CA par source
WITH cmd AS (SELECT commande_id, sum(montant) AS ca FROM ventes_propres GROUP BY 1),
acq AS (SELECT commande_id, trim(lower(source)) AS source, cout_acquisition
        FROM acquisition WHERE date_key BETWEEN 20240101 AND 20251231),
s AS (SELECT a.source, sum(coalesce(c.ca, 0)) AS ca, sum(a.cout_acquisition) AS cout
      FROM acq a LEFT JOIN cmd c USING (commande_id) GROUP BY 1)
SELECT source, round(100 * cout / sum(cout) OVER (), 1) AS part_cout_pct,
               round(100 * ca   / sum(ca)   OVER (), 1) AS part_ca_pct
FROM s ORDER BY part_cout_pct DESC, part_ca_pct DESC;

-- C3. Ratios de conversion web ÷ mobile, par année et par étape
WITH t AS (SELECT left(mois, 4) AS annee, trim(canal) AS canal, visites, ajouts_panier, commandes
           FROM trafic WHERE mois BETWEEN '2024-01' AND '2025-12'),
x AS (SELECT coalesce(annee, '2024-2025') AS annee,
        sum(commandes)     FILTER (WHERE canal='web')    / sum(visites)       FILTER (WHERE canal='web')    AS vc_web,
        sum(commandes)     FILTER (WHERE canal='mobile') / sum(visites)       FILTER (WHERE canal='mobile') AS vc_mob,
        sum(ajouts_panier) FILTER (WHERE canal='web')    / sum(visites)       FILTER (WHERE canal='web')    AS vp_web,
        sum(ajouts_panier) FILTER (WHERE canal='mobile') / sum(visites)       FILTER (WHERE canal='mobile') AS vp_mob,
        sum(commandes)     FILTER (WHERE canal='web')    / sum(ajouts_panier) FILTER (WHERE canal='web')    AS pc_web,
        sum(commandes)     FILTER (WHERE canal='mobile') / sum(ajouts_panier) FILTER (WHERE canal='mobile') AS pc_mob
      FROM t GROUP BY ROLLUP (annee))
SELECT annee, round(100*vc_web, 2) AS vc_web_pct, round(100*vc_mob, 2) AS vc_mob_pct,
       round(vc_web/vc_mob, 2) AS ratio_visite_commande,
       round(vp_web/vp_mob, 2) AS ratio_visite_panier,
       round(pc_web/pc_mob, 2) AS ratio_panier_commande
FROM x ORDER BY annee;
```

*C1 — Smartphones + Ordinateurs* : 225 400,34 € de CA, soit **25,8 % du CA**, et 40 221,91 € de marge, soit **14,1 % de la marge**.

*C2 — Part du coût et part du CA par source*

| Source | Part du coût d'acquisition | Part du CA |
|---|---:|---:|
| paid_search | 80,4 % | 22,2 % |
| affiliation | 11,8 % | 5,2 % |
| social | 7,3 % | 9,4 % |
| email | 0,5 % | 29,2 % |
| direct | 0,0 % | 17,0 % |
| organique | 0,0 % | 16,9 % |

*C3 — Combien de fois le web convertit mieux que le mobile*

| Période | Visite → commande, web | Visite → commande, mobile | Ratio visite → commande | Ratio visite → panier | Ratio panier → commande |
|---|---:|---:|---:|---:|---:|
| 2024 | 3,40 % | 0,90 % | 3,78 | 2,48 | 1,52 |
| 2025 | 2,70 % | 1,70 % | **1,59** | **1,04** | 1,52 |
| 2024-2025 | 3,03 % | 1,29 % | 2,35 | 1,54 | 1,52 |

**La lecture**

- **En 2025, le web ne convertit plus que 1,6 fois mieux que le mobile**, contre 3,8 fois en 2024. Le « 2,3 fois » du rapport est la moyenne des deux ans.
- **En 2025, les deux canaux font jeu égal à l'étape visite → panier** (ratio de 1,04). L'écart restant vient entièrement de l'étape panier → commande.
- **Or c'est justement l'étape dont le taux est quasi constant, donc suspect** : 1,52 sur toutes les périodes (voir q04).

---

## D. Client 9999 dans le périmètre du CA

```sql
SELECT 'brut (8 779 lignes)' AS perimetre, count(*) AS lignes,
       round(sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2))), 2) AS ca
FROM ventes WHERE client_key = 9999
UNION ALL
SELECT 'retenu (7 998 lignes)', count(*), round(sum(montant), 2) FROM ventes_propres WHERE client_key = 9999
UNION ALL
SELECT 'part du CA retenu (%)', NULL,
       round(100 * sum(montant) FILTER (WHERE client_key = 9999) / sum(montant), 2) FROM ventes_propres;
```

| Périmètre | Lignes | CA (€) |
|---|---:|---:|
| Brut (8 779 lignes, chiffre de `contexte.md`) | 132 | 12 364,69 |
| **Retenu (7 998 lignes)** | **121** | **11 618,02** |

Dans le périmètre retenu, le client inconnu pèse **1,33 % du CA**. Le rapport citait les 132 lignes brutes : le bon chiffre est **121 lignes**.

---

**La vérification**

1. **Socle** : 7 998 lignes, **874 240,16 €** de CA et 285 172,44 € de marge. Ce sont les mêmes chiffres que dans q01 à q03.
2. **Bloc A** : le CA (874 240,16 €) et le coût d'acquisition (32 265,51 €) sont identiques à ceux de q05. La marge totale est identique à celle de q03.
3. **Bloc B** : 14 retours pour 15 968,89 €, comme dans q06 (ligne Ordinateurs).
4. **Bloc C** :
   - les parts recalculées sont égales à celles du rapport ;
   - les taux de conversion sont identiques à ceux de q04 (calculés sur le CSV) ;
   - la table `trafic` de la base est identique à `trafic.csv` : 48 lignes, 0 ligne différente dans un sens comme dans l'autre (`EXCEPT ALL`).
5. **Bloc D** : 9999 est la **seule** clé client du périmètre qui n'existe pas dans `clients`, ce qui donne 121 lignes orphelines au total. Seule la colonne `client_key` de `clients` a été lue.

**L'impact** — Ce fichier ne corrige aucun chiffre déjà calculé. Il en ajoute trois qui changent la lecture du rapport :
- **Recommandation 1** : le paid search reste rentable, avec 37 777 € de marge après acquisition.
- **Recommandation 3** : 6 retours d'ordinateurs sur 14 ne relèvent pas du fournisseur.
- **Constat 4** : l'écart de conversion est de 1,6 fois en 2025, et il repose sur l'étape dont les données sont suspectes.

Il corrige aussi un chiffre du rapport : 121 lignes pour le client 9999, au lieu de 132.

**Limites** — La marge par source ne tient compte ni des retours, ni des remises par canal. L'attribution d'une commande à une seule source (`acquisition.source`) est prise telle quelle. On ne sait pas quel modèle d'attribution l'a produite.
