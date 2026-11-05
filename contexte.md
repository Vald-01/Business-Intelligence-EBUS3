# Contexte — Audit PixelShop

> **La mémoire de l'analyse.** Ce document se complète au fur et à mesure :
> chaque fois que vous découvrez quelque chose qui devra s'appliquer **encore**,
> ajoutez-le ici.

## Où noter quoi ?

| Ce que vous découvrez | Où le noter |
|---|---|
| Une **règle** qui doit s'appliquer à chaque calcul | ici, dans « Règles du métier » |
| Une **méthode** ou un traitement à refaire à chaque fois | ici, dans « Ce que nous avons appris » |
| Un **résultat chiffré** (constat, comparaison) | `requetes/`, un fichier par question |
| Une **erreur de l'IA** ou un apprentissage sur l'outil | `journal_ia.md` |
| Le **livrable final** | `rapport/`, en HTML |

## Les fichiers

| Fichier | Contenu | Grain |
|---|---|---|
| `ventes.csv` | Les lignes de commande | 1 ligne = 1 article vendu |
| `clients.csv` | Le référentiel clients | 1 ligne = 1 client |
| `produits.csv` | Le catalogue | 1 ligne = 1 produit |
| `canaux.csv` | Les canaux de vente | 1 ligne = 1 canal |
| `dates.csv` | Le calendrier | 1 ligne = 1 jour |
| `acquisition.csv` | D'où vient chaque commande, et ce qu'elle a coûté | 1 ligne = 1 commande |
| `trafic.csv` | Le tunnel de conversion du site | 1 ligne = 1 mois × 1 canal |
| `retours.csv` | Les retours produits | 1 ligne = 1 retour |
| `avis.csv` | Les avis clients | 1 ligne = 1 avis |

Les fichiers se joignent par `commande_id`, `vente_id`, `date_key`, `client_key`,
`produit_key` et `canal_key`.

## Les règles du métier

> ⚠️ **La section la plus importante.** Une règle = ce qu'un nouveau venu devrait
> connaître pour ne pas se tromper. Tout calcul doit s'y conformer.
>
> **À compléter.** La définition du chiffre d'affaires n'est pas fournie : c'est
> Le Chiffre d'Affaires (CA) correspond à la somme des montants réellement encaissés (montant_vente dans ventes.csv), net de remises commerciales. Les retours enregistrés dans retours.csv ne sont pas soustraits directement du CA brut pour mesurer l'activité commerciale brute, mais ils sont comptabilisés séparément dans l'axe qualité pour évaluer la marge nette perdue..

- Les montants sont en euros.
- `montant_brut` est le montant avant remise ; `montant_vente` est ce qui a
  effectivement été encaissé, remise déduite.
- `marge` = `montant_vente` − `cout_total`.
- `trafic.csv` ne concerne que le site : le magasin et la place de marché n'y
  figurent pas.
- **Définition du chiffre d'affaires retenue :** _(à compléter)_
- **Période d'analyse :** __
- **Traitement des cas limites :** _(à compléter)_

## Ce que nous avons appris sur les données (règles et méthode)

> Ici, uniquement ce qui change la façon de travailler **désormais** : une règle,
> une convention, un traitement à appliquer à chaque calcul.
> Un **résultat chiffré** va dans `requetes/`, pas ici.

### Anomalie 1 : Format texte et séparateur décimal sur `montant_vente`
* **Fichier / Table :** `donnees/ventes.csv` / table `ventes`
* **Constat :** La colonne `montant_vente` est stockée sous forme de texte (`varchar`), et 130 lignes utilisent une virgule décimale (ex. `76,83`) au lieu d'un point.
* **Impact :** Tout calcul d'agrégation direct (`SUM`, `AVG`) échoue ou ignore 12 718,20 € de chiffre d'affaires.
* **Traitement appliqué :** Normalisation et conversion systématique dans les requêtes via `TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2))` sans altérer le fichier CSV source.
* **Vérification :** Contrôle sous DuckDB CLI du format de `montant_vente` : confirmation du type `VARCHAR` et identification des 130 lignes avec séparateur virgule, démontrant qu'une conversion naïve ignore 12 718,20 € de chiffre d'affaires par rapport au montant réel corrigé (954 007,24 €).
* **Requête SQL de contrôle :**
SELECT 
    count(*) AS total_lignes,
    count(*) FILTER (WHERE montant_vente LIKE '%,%') AS lignes_virgule,
    round(sum(TRY_CAST(montant_vente AS DOUBLE)), 2) AS ca_naif_sans_virgule,
    round(sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)), 2) AS ca_reel_corrige,
    round(
        sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)) - 
        sum(TRY_CAST(montant_vente AS DOUBLE)), 
        2
    ) AS chiffre_affaires_perdu
FROM ventes; 

### Anomalie 2 : Doublons d'identifiants sur vente_id
**Fichier / Table :** donnees/ventes.csv / table ventes

**Constat :** 172 identifiants vente_id apparaissent 2 fois dans les données, représentant 344 lignes strictement identiques.

 **Impact :** Le chiffre d'affaires total est artificiellement gonflé de 18 747,58 €.

**Traitement appliqué :** Dédoublonnement systématique au sein des requêtes SQL en utilisant la fonction de fenêtrage ROW_NUMBER() OVER (PARTITION BY vente_id ORDER BY date_key) = 1 ou une clause QUALIFY.

**Vérification :** Contrôle sous DuckDB CLI de l'unicité de vente_id : confirmation que 172 identifiants apparaissent en double (344 lignes identiques au total) et que l'absence de dédoublonnage gonfle artificiellement le chiffre d'affaires de 18 747,58 €.;

**Requête SQL de contrôle :**
WITH doublons AS (
    SELECT 
        *,
        row_number() OVER (PARTITION BY vente_id ORDER BY date_key) AS rang
    FROM ventes
)
SELECT 
    count(DISTINCT vente_id) FILTER (WHERE rang > 1) AS nb_identifiants_dupliques,
    count(*) FILTER (WHERE rang > 1) AS nb_lignes_en_trop,
    round(sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)), 2) AS ca_brut_avec_doublons,
    round(sum(CASE WHEN rang = 1 
                   THEN TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE) 
                   ELSE 0 END), 2) AS ca_reel_dedoublonne,
    round(sum(CASE WHEN rang > 1 
                   THEN TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE) 
                   ELSE 0 END), 2) AS ca_gonfle_artificiellement
FROM doublons;

### Anomalie 3 : Clé client orpheline (client_key = 9999)
**Fichier / Table :** donnees/ventes.csv (table ventes) vers donnees/clients.csv (table clients)

**Constat :** 132 lignes de vente pointent vers un client_key = 9999, alors que le référentiel clients s'arrête à la clé 1 200.

 **Impact :** Une jointure interne stricte (INNER JOIN) entre ventes et clients masque et fait disparaître 12 364,69 € de chiffre d'affaires.

**Traitement appliqué :** Utilisation obligatoire d'un LEFT JOIN dans l'ensemble des requêtes d'analyse client/segment, en traitant la valeur 9999 sous le libellé « Client inconnu / Non renseigné ».

**Vérification :** Contrôle sous DuckDB CLI de l'impact de la clé orpheline client_key = 9999 : confirmation que 132 ventes sont concernées et qu'une jointure classique (INNER JOIN) avec la table clients supprime silencieusement 12 364,69 € de chiffre d'affaires.

**Requête SQL de contrôle :** 
SELECT 
    count(*) AS total_lignes_ventes,
    round(sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)), 2) AS ca_total_reel,
    count(c.client_key) AS lignes_apres_join_classique,
    round(sum(CASE WHEN c.client_key IS NOT NULL 
                   THEN TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE) 
                   ELSE 0 END), 2) AS ca_apres_join_classique,
    count(*) FILTER (WHERE c.client_key IS NULL) AS nb_ventes_orphelines,
    round(sum(CASE WHEN c.client_key IS NULL 
                   THEN TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE) 
                   ELSE 0 END), 2) AS ca_perdu_orphelins
FROM ventes v
LEFT JOIN clients c ON v.client_key = c.client_key;


## Ce que nous ne savons pas

- _(à compléter honnêtement : ce qu'on devrait vérifier et qu'on n'a pas vérifié)_
