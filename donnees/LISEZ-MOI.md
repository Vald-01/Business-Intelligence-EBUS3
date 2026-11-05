# Les données PixelShop

> **Ce dossier est une source. Il ne se modifie jamais.**

Vous recevez l'export brut du système de gestion de PixelShop, **tel qu'il sort de
l'ERP**. Il n'a pas été préparé pour l'analyse. Une partie de votre travail est de
déterminer ce qui est fiable, ce qui ne l'est pas, et de le documenter.

> **Lecture seule ne veut pas dire « ne rien corriger ».** Vous ne modifiez pas
> ces fichiers, mais vous pouvez transformer les données dans vos requêtes
> (`CAST`, `replace`, normalisation, dédoublonnage) ou créer une vue/table de
> travail dans un fichier séparé. Voir `../requetes/README.md`.

---

## Les fichiers

| Fichier | Contenu | Grain | Lignes |
|---|---|---|---|
| `ventes.csv` | Les lignes de commande | 1 ligne = 1 article vendu | 8 779 |
| `clients.csv` | Le référentiel clients | 1 ligne = 1 client | 1 200 |
| `produits.csv` | Le catalogue | 1 ligne = 1 produit | 100 |
| `canaux.csv` | Les canaux de vente | 1 ligne = 1 canal | 4 |
| `dates.csv` | Le calendrier | 1 ligne = 1 jour | 731 |
| `acquisition.csv` | D'où vient chaque commande, et ce qu'elle a coûté | 1 ligne = 1 commande | 4 500 |
| `trafic.csv` | Le tunnel de conversion du site | 1 ligne = 1 mois × 1 canal | 48 |
| `retours.csv` | Les retours produits | 1 ligne = 1 retour | 863 |
| `avis.csv` | Les avis clients | 1 ligne = 1 avis | 1 224 |

Les fichiers se joignent par leurs clés : `commande_id`, `vente_id`, `date_key`,
`client_key`, `produit_key`, `canal_key`.

---

## Dictionnaire des colonnes

### `ventes.csv`

| Colonne | Signification |
|---|---|
| `vente_id` | Identifiant de la ligne de vente |
| `commande_id` | Identifiant de la commande (plusieurs lignes par commande) |
| `date_key` | Date, au format `AAAAMMJJ` |
| `client_key`, `produit_key`, `canal_key` | Références vers les autres fichiers |
| `statut` | État de la commande |
| `quantite` | Nombre d'articles |
| `prix_unitaire` | Prix de vente unitaire |
| `remise` | Remise appliquée |
| `montant_brut` | `quantite` × `prix_unitaire`, avant remise |
| `montant_vente` | Ce qui a effectivement été encaissé, remise déduite |
| `cout_total` | Ce que l'article nous a coûté |
| `marge` | `montant_vente` − `cout_total` |

### `acquisition.csv`

| Colonne | Signification |
|---|---|
| `commande_id` | La commande concernée |
| `date_key` | Date de la commande |
| `source` | Comment le client nous a trouvés : `direct`, `organique`, `email`, `social`, `paid_search` (recherche payante), `affiliation` |
| `cout_acquisition` | Ce que cette commande nous a coûté en marketing |

### `trafic.csv`

> Uniquement le site : le magasin et la place de marché ne sont pas notre trafic.

| Colonne | Signification |
|---|---|
| `mois` | Mois, au format `AAAA-MM` |
| `canal` | `web` ou `mobile` |
| `visites` | Nombre de visites |
| `ajouts_panier` | Nombre de paniers remplis |
| `commandes` | Nombre de commandes passées |

### `retours.csv`

| Colonne | Signification |
|---|---|
| `retour_id` | Identifiant du retour |
| `vente_id` | La ligne de vente renvoyée |
| `date_retour` | Date du retour |
| `motif` | `taille_inadaptee`, `produit_defectueux`, `ne_correspond_pas`, `changement_d_avis`, `erreur_de_commande`, `livraison_en_retard` |
| `quantite_retournee` | Nombre d'articles renvoyés |
| `montant_rembourse` | Somme rendue au client |
| `cout_traitement` | Ce que le retour nous coûte en logistique |

### `avis.csv`

| Colonne | Signification |
|---|---|
| `avis_id` | Identifiant de l'avis |
| `vente_id` | La ligne de vente commentée |
| `produit_key` | Le produit commenté |
| `date_avis` | Date de l'avis |
| `note` | Note de 1 à 5 |
| `commentaire` | Le commentaire, en texte libre |

### `clients.csv`

`nom`, `email`, `ville`, `pays`, `segment` (particulier, professionnel, VIP),
`date_inscription`.

### `produits.csv`

`nom`, `categorie`, `famille`, `marque`, `prix_catalogue`.

### `dates.csv`

`date`, `annee`, `trimestre`, `mois`, `semaine`, `jour`, `jour_semaine`,
`est_weekend`.

---

## Explorer les données

### La base prête à l'emploi

Le dossier contient `pixelshope_ia.duckdb` : les 9 tables, déjà importées.

```bash
duckdb -ui -readonly donnees/pixelshope_ia.duckdb
```

L'option `-readonly` veut dire ce qu'elle dit : **en lecture seule**. Comme les
CSV, cette base est une source — on ne la modifie pas.

### … ou directement sur les CSV

DuckDB lit les CSV directement, par leur chemin — **aucun import n'est nécessaire** :

```sql
SELECT count(*) FROM 'donnees/ventes.csv';
```

### Et si vous reconstruisez la base vous-même

```sql
CREATE TABLE ventes AS SELECT * FROM 'donnees/ventes.csv';
```

> 💡 **Importer ne nettoie rien.** Copier un CSV dans une table recopie les
> données **telles quelles**, avec leurs défauts. Ce que vous voyez dans la
> source, vous le retrouverez dans la table — et l'agent aussi.

---

## Vérifier que les données n'ont pas été modifiées

Sur macOS ou Linux :

```bash
cd donnees
shasum -a 256 -c SHA256SUMS.txt
```

Toutes les lignes doivent répondre `OK`.
