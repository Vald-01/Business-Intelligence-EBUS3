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
> à vous de la proposer, de la justifier et de l'écrire ici.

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

- ### Anomalie 1 : Format texte et séparateur décimal sur `montant_vente`
  **Fichier / Table :** `donnees/ventes.csv` / table `ventes`
  **Constat :** La colonne `montant_vente` est stockée sous forme de texte (`varchar`), et 130 lignes utilisent une virgule décimale (ex. `76,83`) au lieu d'un point.
  **Impact :** Tout calcul d'agrégation direct (`SUM`, `AVG`) échoue ou ignore 12 718,20 € de Chiffre d'Affaires.
  **Traitement appliqué :** Normalisation et conversion dans les requêtes via `TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2))` sans altérer le fichier CSV source.
  **Vérification :** Nous avons fait une requête SQL pour compter combien de lignes contiennet une virgule au lieu d'un point :
    SELECT count(*) AS total_lignes,
    -- 1. Compte les lignes qui contiennent une virgule
    count(*) FILTER (WHERE montant_vente LIKE '%,%') AS lignes_virgule,
    
    -- 2. Ce qu'un calcul naïf avec TRY_CAST rapporte (les virgules deviennent NULL)
    round(sum(TRY_CAST(montant_vente AS DOUBLE)), 2) AS ca_naif_sans_virgule,
    
    -- 3. Le CA réel après remplacement de la virgule par un point
    round(sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)), 2) AS ca_reel_corrige,
    
    -- 4. Le montant exact qui disparaît si on ne traite pas la virgule
    round(sum(TRY_CAST(replace(trim(montant_vente), ',', '.') AS DOUBLE)) - sum(TRY_CAST(montant_vente AS DOUBLE)), 2) AS chiffre_affaires_perdu
    FROM ventes;

- ### Anomalie 2 : Doublons d'identifiants sur `vente_id`
  **Fichier / Table :** `donnees/ventes.csv` / table `ventes`
  **Constat :** 172 identifiants `vente_id` apparaissent 2 fois dans les données, représentant 344 lignes strictement identiques.
  **Impact :** Le Chiffre d'Affaires total est artificiellement gonflé de 18 747,58 €.
  **Traitement appliqué :** Dédoublonnement systématique au sein des requêtes SQL en utilisant la fonction de fenêtrage `ROW_NUMBER() OVER (PARTITION BY vente_id ORDER BY date_key) = 1`.
  **Vérification :** Nous avons fait une requête SQL pour vérifier qu'il y avait bien 172 doublons : 
    SELECT count(*) AS total_doublons
    FROM (
    SELECT vente_id
    FROM ventes
    GROUP BY vente_id
    HAVING count(*) > 1
    );

- ### Anomalie 3 : Clé client orpheline (`client_key = 9999`)
  **Fichier / Table :** `donnees/ventes.csv` (table `ventes`) vers `donnees/clients.csv` (table `clients`)
  **Constat :** 132 lignes de vente pointent vers un `client_key = 9999`, alors que le référentiel `clients` s'arrête à la clé 1 200.
  **Impact :** Une jointure interne stricte (`INNER JOIN`) entre `ventes` et `clients` masque et fait disparaître 12 364,69 € de Chiffre d'Affaires.
  **Traitement appliqué :** Utilisation obligatoire d'un `LEFT JOIN` dans l'ensemble des requêtes, en traitant la valeur `9999` sous le libellé « Client inconnu / Non renseigné ».
  **Vérification :** Nous avons fait une requête SQL pour vérifier :
    SELECT (SELECT count(*) FROM clients WHERE client_key = 9999) AS existe_dans_clients, count(*) AS nb_ventes_client_9999
    FROM ventes
    WHERE client_key = 9999;


## Ce que nous ne savons pas

- _(à compléter honnêtement : ce qu'on devrait vérifier et qu'on n'a pas vérifié)_
