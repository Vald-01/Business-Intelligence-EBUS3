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

- Les montants sont en euros.
- `montant_brut` est le montant avant remise ; `montant_vente` est ce qui a
  effectivement été encaissé, remise déduite.
- `marge` = `montant_vente` − `cout_total`.
- `trafic.csv` ne concerne que le site : le magasin et la place de marché n'y
  figurent pas.
- **Définition du chiffre d'affaires retenue :** on prend la somme de `montant_vente`, c'est-à-dire ce que le client a vraiment payé après remise. On compte uniquement les ventes livrées : les commandes annulées ne sont pas prises en compte, puisque l'argent n'a jamais été encaissé. Avant de calculer, on enlève les lignes en double (même `vente_id`), on remplace les virgules par des points dans les montants et on uniformise le statut. On ne retire pas les retours du CA : ils sont analysés à part, dans l'axe qualité (q06).
- **Période d'analyse :** du 01/01/2024 au 31/12/2025, ce qui correspond aux deux années du calendrier (`dates.csv`). Les ventes du 15/11/2023 et du 15/01/2026 sont exclues car ce sont deux journées isolées, en dehors du calendrier, et on ne peut pas savoir si ce sont de vraies ventes ou des erreurs de saisie.
- **Traitement des cas limites :** les ventes avec le client 9999, qui n'existe pas dans `clients.csv`, sont gardées sous "client inconnu" pour ne pas perdre de CA. On supprime les espaces en trop dans les segments clients. Comme `acquisition` compte une ligne par commande et `ventes` une ligne par article, on regroupe d'abord les ventes par commande avant de joindre les deux sinon les coûts marketing sont comptés plusieurs fois.
- **Commandes partielles :** certaines commandes ont une partie de leurs lignes sur une date hors période ou impossible. On applique les règles ligne par ligne : on garde les lignes valides et on exclut les autres, même si la commande se retrouve comptée en partie. C'est la seule façon de rester cohérent avec le CA de q01.
- **Colonne remise :** la remise est normalement un taux entre 0 et 1 (0,13 = 13 %), mais certaines lignes l'ont en pourcentage (de 5,5 à 37,4). Pour toute analyse des remises, on divise par 100 les valeurs supérieures à 1. Le CA et la marge ne sont pas touchés, car `montant_vente` est déjà correctement calculé sur ces lignes.
- **Statuts :** les données ne contiennent que deux statuts, « livrée » et « annulée », mais écrits de plusieurs façons (livree, Livrée, LIVREE, annulee, Annulée, ANNULEE). On les met en minuscules sans accent, puis on garde `livree` et on exclut `annulee`.
- **Période pour les autres fichiers :** pour `retours` et `avis`, on garde ceux qui concernent une vente de la période (on filtre sur la date de la vente, pas sur la date du retour ou de l'avis). Pour `acquisition`, on garde les commandes de la période. Pour `trafic`, on garde les mois de 2024-01 à 2025-12.
- **Dates impossibles :** certaines ventes ont une date qui n'existe pas (30 février, 31 avril, 31 juin). Comme on ne peut pas savoir la vraie date, ces lignes sont exclues et leur montant est signalé.
- **Format des montants :** seule `montant_vente` est stockée en texte avec parfois une virgule. `montant_brut`, `cout_total` et `marge` sont déjà des nombres.
- **Coût d'acquisition des commandes annulées :** on le garde dans les coûts, car l'argent du marketing a été dépensé même si la commande a été annulée.
- **Commandes de `trafic.csv` :** elles comptent les commandes passées, annulées comprises (vérifié en q04). On ne divise donc jamais le CA, qui ne compte que les livrées, par les commandes de `trafic`.

## Ce que nous avons appris sur les données (règles et méthode)

> Ici, uniquement ce qui change la façon de travailler **désormais** : une règle,
> une convention, un traitement à appliquer à chaque calcul.
> Un **résultat chiffré** va dans `requetes/`, pas ici.

### Anomalie 1 : Format texte et séparateur décimal sur `montant_vente`
* **Fichier / Table :** `donnees/ventes.csv` / table `ventes`
* **Constat :** La colonne `montant_vente` est stockée sous forme de texte (`varchar`), et 130 lignes utilisent une virgule décimale (ex. `76,83`) au lieu d'un point.
* **Impact :** Tout calcul d'agrégation direct (`SUM`, `AVG`) échoue ou ignore 12 718,20 € de chiffre d'affaires.
* **Traitement appliqué :** Normalisation et conversion systématique dans les requêtes via `TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2))` sans altérer le fichier CSV source.
* **Vérification :** Contrôle sous DuckDB CLI du format de `montant_vente` : confirmation du type `VARCHAR` et identification des 130 lignes avec séparateur virgule, démontrant qu'une conversion naïve ignore 12 718,20 € de chiffre d'affaires par rapport au montant toutes lignes confondues après conversion (954 007,24 €). Attention : ce montant contient encore les doublons, les annulées et les dates hors période. Le CA retenu est de 874 240,16 € (voir q01).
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

 **Impact :** Le chiffre d'affaires total est artificiellement gonflé de 18 747,58 €. Dans le périmètre du CA (livrées, 2024-2025), l'effet réel est de 18 038,28 € : les 709,30 € restants portent sur des lignes exclues de toute façon (voir q01).

**Traitement appliqué :** Dédoublonnement systématique au sein des requêtes SQL en utilisant la fonction de fenêtrage ROW_NUMBER() OVER (PARTITION BY vente_id ORDER BY date_key) = 1 ou une clause QUALIFY.

**Vérification :** Contrôle sous DuckDB CLI de l'unicité de vente_id : confirmation que 172 identifiants apparaissent en double (344 lignes identiques au total) pour 18 747,58 € de lignes en trop. Dans le périmètre du CA, l'absence de dédoublonnage le gonflerait de 18 038,28 € (voir Impact ci-dessus et q01).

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

**Traitement appliqué :** Utilisation obligatoire d'un LEFT JOIN dans l'ensemble des requêtes d'analyse client/segment, en traitant la valeur 9999 sous le libellé « client inconnu ».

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


### Anomalie 4 : Dates hors période et dates impossibles
**Fichier / Table :** donnees/ventes.csv / table ventes

**Constat :** des ventes sont datées du 15/11/2023 et du 15/01/2026, en dehors du calendrier `dates.csv`, et d'autres ont une date qui n'existe pas (20240230, 20240431, 20250631).

**Impact :** dans le périmètre des ventes livrées, 5 560,18 € sont hors période et 6 648,50 € sont sur des dates impossibles (voir q01).

**Traitement appliqué :** filtre `date_key BETWEEN 20240101 AND 20251231`, puis exclusion des dates qui ne passent pas `try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d')`. Les montants exclus sont chiffrés dans q01.

### Anomalie 5 : Remise saisie tantôt en taux, tantôt en pourcentage
**Fichier / Table :** donnees/ventes.csv / table ventes

**Constat :** la colonne `remise` est un taux entre 0 et 1 pour la plupart des lignes, mais 86 lignes l'ont en pourcentage (de 5,5 à 37,4).

**Impact :** aucun sur le CA ni sur la marge, car `montant_vente` est bien calculé sur ces lignes. Par contre, toute moyenne des remises serait faussée (voir q03).

**Traitement appliqué :** pour toute analyse des remises, on divise par 100 les valeurs supérieures à 1.

**Vérification :** requête du bloc D de q03, sur les 8 607 lignes dédoublonnées : 86 remises en pourcentage, de 5,5 à 37,4. Sur ces lignes, `montant_vente` = `montant_brut × (1 − remise/100)`, avec 0,005 € d'écart au plus.

### Anomalie 6 : Fichier clients mal saisi (villes et segments)
**Fichier / Table :** donnees/clients.csv / table clients

**Constat :** sur 1 200 clients :
- 24 n'ont pas de ville ;
- 35 ont leur ville écrite en majuscules (`LILLE` à côté de `Lille`), ce qui donne 43 graphies pour 24 villes réelles ;
- 24 ont un segment suivi d'un espace (`particulier `, `pro `, `vip `).

**Impact :** aucun sur le CA total. Sans `trim`, une analyse par segment crée 3 segments fantômes et classe mal 132 lignes de vente (14 538,03 €). Les clients sans ville portent 139 lignes (12 591,38 €). Voir q11.

**Traitement appliqué :** `trim(segment)` pour toute analyse par segment (règle « Traitement des cas limites ») ; `upper(trim(ville))` et un libellé « ville inconnue » pour toute analyse par ville. On ne lit jamais `nom` ni `email`.

## Ce que nous ne savons pas

- **La vraie date des lignes exclues.** Pour les ventes hors période ou à date impossible, la date de la commande dans `acquisition` est valide, et les retours tombent toujours 3 à 21 jours après cette date (q05, q06). `acquisition` contient donc probablement la bonne date. On ne l'a pas utilisée, parce qu'on ne peut pas le prouver et que l'effet reste faible (0,75 % du CA pour les dates impossibles, q01). C'est une piste d'amélioration.
- **La fiabilité de `trafic.csv`.** Le taux panier → commande est presque identique tous les mois (21 % sur mobile, 32 % sur web, q04). Ça ressemble à des chiffres générés à partir d'un taux fixe plutôt qu'à de vraies mesures. Les conclusions sur cette étape du tunnel sont donc à prendre avec prudence.
- **La cause des ventes à perte.** 704 lignes ont une marge négative (−13 642,73 €, q03), surtout en Beauté et en Ordinateurs. Les remises sont la piste principale (q03, bloc E). Les lignes sans remise ne pèsent que 694,45 € des pertes, et celles à 30 % de remise et plus en pèsent 8 199,68 € ; le taux de marge passe de 41,1 % sans remise à 8,0 % à partir de 30 %. On ne sait pas si ces remises étaient des promotions voulues ou des erreurs.
- **Le vrai client des ventes 9999.** Dans 91 des 121 lignes retenues (8 774,15 €), les autres lignes de la même commande portent un seul et même vrai client (q11). On pourrait donc probablement le retrouver. On ne l'a pas fait : la règle actuelle garde ces ventes sous « client inconnu », et l'effet ne porte que sur les analyses par segment. Pour les 30 autres lignes, rien ne permet de retrouver le client.
- **Le coût réel d'un retour.** On connaît le montant remboursé et le coût de traitement, mais pas ce que devient le produit retourné (remis en vente ou perdu). On ne peut donc pas calculer la marge réellement perdue à cause des retours, seulement le montant remboursé.
- **Les 288 commandes avec un coût d'acquisition mais sans CA** (2 014,85 €, q05) : 259 annulées et 29 dont toutes les lignes ont une date anormale. Leur coût est gardé, conformément à nos règles.
