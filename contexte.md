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
- **Période d'analyse :** _15 novembre 2023 au 15 janvier 2026_
- **Traitement des cas limites :** _(à compléter)_

## Ce que nous avons appris sur les données (règles et méthode)

> Ici, uniquement ce qui change la façon de travailler **désormais** : une règle,
> une convention, un traitement à appliquer à chaque calcul.
> Un **résultat chiffré** va dans `requetes/`, pas ici.

- _(à compléter au fur et à mesure)_
- Anomalie 1 : Type de données textuel pour les montants de vente
**Fichier / Table :** `ventes.csv` / table `ventes`
**Constat :** La colonne `montant_vente` est importée en `varchar` (texte) au lieu de `double` (nombre décimal).
**Impact :** Impossible d'exécuter des agrégations mathématiques directes (`SUM`, `AVG`) ; une tentative de calcul lève une erreur SQL.
**Traitement appliqué :** Utilisation de `TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE)` dans toutes les requêtes SQL, sans altérer le fichier source original.

## Ce que nous ne savons pas

- _(à compléter honnêtement : ce qu'on devrait vérifier et qu'on n'a pas vérifié)_
