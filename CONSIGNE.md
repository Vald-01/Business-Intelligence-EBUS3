# Audit de la plateforme PixelShop

**Travail de groupe — 3 personnes maximum — à rendre le dernier jour des examens**

---

## Le contexte

PixelShop est une boutique en ligne. Le comité de direction veut savoir ce qui
tire et ce qui freine son chiffre d'affaires, et comment améliorer la plateforme.

Vous êtes l'équipe d'analyse. Vous recevez un export brut du système de gestion,
**tel qu'il sort de l'ERP**. Il n'a pas été préparé pour l'analyse : c'est à vous
de déterminer ce qui est fiable, ce qui ne l'est pas, et de le documenter.

---

## La mission

Produire un **audit de la plateforme** qui :

1. mesure la performance commerciale ;
2. identifie les sources d'acquisition rentables et celles qui coûtent ;
3. repère les points de fuite du parcours client ;
4. mesure le coût réel de la qualité (retours, avis) ;
5. propose un plan d'amélioration priorisé, avec une place raisonnée pour l'IA.

---

## Les quatre axes de l'audit

| Axe | Questions auxquelles répondre |
|---|---|
| **Performance** | Combien vendons-nous ? Avec quelle marge ? À quel rythme ? |
| **Acquisition** | Quelles sources apportent du chiffre d'affaires rentable, et à quel coût ? |
| **Conversion** | Où le parcours client fuit-il ? |
| **Qualité** | Où perdons-nous de la marge à cause des retours et de l'insatisfaction ? |

---

## Les livrables

### 1. `rapport/` — le rapport final, en HTML

Le dossier `rapport/` contient **uniquement des fichiers HTML** qui constituent
le rapport à rendre. Pas de Markdown, pas de PDF : le rapport est un document
HTML, lisible dans un navigateur.

- Il peut tenir dans **un seul fichier HTML** ou être découpé en **plusieurs
  pages HTML**. Si vous faites plusieurs pages, prévoyez un point d'entrée
  `index.html`.
- **Il n'y a pas de limite de pages.** Le rapport doit rester lisible et
  hiérarchisé : un comité de direction lit peu. **Le volume n'est pas noté.**
- Il contient :
  - un **résumé exécutif** de 5 lignes ;
  - votre **méthode** et le résultat de vos contrôles de qualité des données ;
  - **3 à 5 constats** couvrant les 4 axes, chacun avec son chiffre et sa preuve ;
  - **2 à 4 recommandations priorisées** ;
  - une **feuille de route IA** avec 2 cas d'usage ;
  - une section **« ce qu'il ne faut pas confier à l'IA »**.
- **Un ou plusieurs graphiques**, selon ce qui est nécessaire pour porter le
  message. C'est à vous de juger : un graphique suffit parfois ; parfois deux se
  complètent. Ce qui compte, c'est que **chaque graphique ait une fonction** et
  que l'ensemble reste lisible.
- Le titre du rapport (ou de la page) **est** le message.
- Indiquez la source et la requête qui ont produit les données.

> Vous pouvez créer un sous-dossier `rapport/brouillons/` pour vos versions
> intermédiaires. Il ne fait pas partie du rendu final.

Chaque constat doit renvoyer au fichier de `requetes/` qui l'a produit.

### 2. `requetes/`

Un fichier par question, nommé `q01-...`, `q02-...`.

Chaque fichier contient : la question, la source (CSV ou base DuckDB), la requête,
le résultat et la lecture.

**Exigence technique :**

- au moins **3 requêtes** exécutées directement sur les CSV
  (`FROM 'donnees/ventes.csv'`) ;
- au moins **3 requêtes** exécutées sur la base DuckDB (`FROM ventes`) ;
- au moins **1 fichier** qui compare le même indicateur calculé par les deux voies,
  et explique l'écart s'il y en a un.

### 3. `journal_ia.md`

Le journal de bord de votre usage de l'IA :

- les **5 prompts clés** (exploration, relance, vérification, correction, mise en forme) ;
- les **rôles** utilisés, et les modifications que vous leur avez apportées (ou
  pourquoi vous les avez gardés tels quels) ;
- **2 erreurs d'IA attrapées** : une erreur de chiffre et une erreur de raisonnement ;
- **ce que vous n'avez pas délégué**, et pourquoi ;
- la **répartition du travail** entre les membres du groupe.

### 4. La répartition du travail

Un tableau simple, dans `journal_ia.md` : qui a fait quoi, qui a vérifié quoi.

---

## Les règles

1. **`donnees/` est en lecture seule.** On ne modifie jamais une source. Cela ne
   veut pas dire « ne rien corriger » : vous pouvez **transformer** les données
   dans vos requêtes (`CAST`, `replace`, `lower`, dédoublonnage, normalisation)
   ou créer une **vue/table de travail** dans un fichier séparé. La source reste
   intacte ; la correction est écrite, justifiée et reproductible dans
   `requetes/`.
2. **Chaque chiffre du rapport renvoie à un fichier de `requetes/`.** Un constat
   sans preuve n'est pas un constat, c'est une affirmation.
3. **La définition du chiffre d'affaires n'est pas fournie.** Vous devez en
   proposer une, la justifier, l'écrire dans `contexte.md` et l'appliquer à tous
   vos calculs. Un chiffre sans définition explicite ne sera pas considéré comme
   vérifiable.
4. **Contrôlez la qualité des données.** Votre audit doit documenter au moins
   **3 anomalies** (doublons, valeurs manquantes, formats, clés orphelines,
   incohérences de statut, etc.), leur impact sur les chiffres, et la façon dont
   vous les avez traitées.
5. **Si une donnée manque, dites-le.** N'inventez pas, n'estimez pas en silence.
6. **Utilisez DuckDB et les CSV.** Les deux voies doivent apparaître dans
   `requetes/`.
7. **Guidez l'IA, ne la laissez pas décider.** Vous pouvez déléguer l'exploration,
   les calculs et la rédaction. Vous ne déléguez pas le jugement : la définition
   du CA, le choix des recommandations et la décision de ce qui est publiable
   restent humains.
8. **Ne confiez pas de données personnelles à un agent.** Les données sont
   synthétiques, mais la règle professionnelle s'applique.
9. **Toute correction doit être documentée.** Si vous corrigez un type, une
   casse, un format, un doublon ou une clé orpheline, indiquez l'anomalie, la
   correction et son impact sur le chiffre (avant / après). Un chiffre corrigé
   sans trace n'est pas vérifiable.
10. **Vous pouvez demander à l'IA d'écrire la requête SQL.** Ce n'est pas la
    peine de l'écrire à la main. Ce qui compte, c'est que vous ayez trouvé
    l'erreur et que vous sachiez expliquer, en une ou deux phrases, pourquoi la
    correction est nécessaire et ce qu'elle change. Si vous ne pouvez pas
    l'expliquer, le chiffre ne vaut pas.

---

## Le calendrier

- **Lancement :** [à compléter]
- **Remise :** le dernier jour des examens
- **Format de remise :** une archive `numero_du_groupe.zip` contenant
  **tout le dossier de travail** (`audit_pixelshope/`), tous les fichiers
  inclus : `rapport/`, `requetes/`, `journal_ia.md`, `contexte.md`, `AGENTS.md`,
  `opencode.json`, `.opencode/agents/` et `donnees/`.

---

## Ce qui est fourni

- `donnees/` : les 9 CSV et la base `pixelshope_ia.duckdb`, en lecture seule.
- `contexte.md` : la mémoire de l'analyse, à compléter.
- `AGENTS.md` : la porte d'entrée lue automatiquement par l'équipe.
- `.opencode/agents/` : quatre rôles fournis, **modifiables**.
- `rapport/` : le dossier du rapport final, à remplir avec vos fichiers HTML.
- `requetes/README.md` : le gabarit d'une requête.
- `journal_ia.md` : le gabarit du journal.

---

## Le conseil qui vaut tout le reste

> **L'IA ne connaît pas les conventions de votre métier.**
> Ce qui n'est pas écrit dans `contexte.md` n'existe pour personne.
> Et un chiffre qui a l'air raisonnable n'est pas forcément un chiffre juste.
