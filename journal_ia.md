# Journal IA — Audit PixelShop

> Ce journal n'est pas une formalité. C'est la preuve que vous avez **guidé**
> l'IA, et pas l'inverse.

---

## Membres et répartition

| Membre | Rôle dans le groupe | Ce qu'il a fait | Ce qu'il a vérifié |
|---|---|---|---|
| Valentin | Orchestrateur et rédacteur | A organisé le travail, lancé les sessions opencode puis Claude Code et fait rédiger le rapport, avec Arnaud | A relu le rapport et vérifié que chaque chiffre renvoie à un fichier de requetes/ |
| Arnaud | Challenger | A fait produire q01 à q08 et le rapport avec l'IA, avec Valentin. A relu les requêtes et le rapport pour chercher ce qui ne tient pas | A contrôlé que les règles de contexte.md étaient appliquées partout, et repéré les erreurs de l'IA |
| Lilou | Analyste | A suivi les requêtes q01 à q07, fait créer q09 et q10 et complété les règles de contexte.md quand une règle manquait | A comparé les chiffres de chaque requête avec le CA de q01 |
---

## Modèle(s) utilisé(s)

- **opencode** avec DeepSeek V4.1 Flash (gratuit) et les 4 agents fournis : pour les Prompts 1 et 2 et la requête q01.
- **Claude Code** (dans VS Code) à partir de la q02 : le quota gratuit d'opencode était épuisé, et le modèle était très lent (24 minutes pour la seule q01). On a repris les règles et le gabarit de q01 dans chaque prompt pour garder la même méthode.
- **Claude** (chat) comme aide à côté : pour comprendre la consigne, relire les réponses des agents, recalculer certains chiffres de façon indépendante et nous aider à structurer ce journal.
- **GitHub Copilot** (dans VS Code, modèle GPT-6 Luna choisi automatiquement) : pour créer q09 et q10 et corriger le rapport, q01 et q02 après une dernière relecture. 

---

## Les 5 prompts clés

### Prompt 1 — Exploration initiale

**Prompt :**

```
Analyse la structure et les données du fichier DuckDB (donnees/pixelshope_ia.duckdb) ou des CSV dans donnees/. Trouve-moi 3 anomalies concrètes dans les tables (par exemple des types de données bizarres comme du texte pour des montants, des valeurs nuls, des incohérences de marges ou des clés orphelines). Rédige le résumé de ces 3 anomalies sous forme de Markdown propre pour qu'on puisse l'insérer directement dans contexte.md avec le lieu, le problème, l'impact et la solution SQL.
```

**Réponse obtenue :**

L'IA a trouvé 3 anomalies majeures (montant_vente en texte avec virgule, doublons de vente_id, client_key = 9999 orphelin) avec des solutions en vues SQL et des chiffres d'impact précis.

**Ce que j'ai changé / relancé :**

Nous avons demandé une synthèse courte pour valider la compréhension avant intégration.

---

### Prompt 2 — Relance sur un point précis

**Prompt :**

```
Lis contexte.md et AGENTS.md. Ne calcule rien. Résume en 6 puces maximum les règles du métier que tu devras appliquer à chaque calcul, y compris la définition du CA et la période. Si une règle te paraît ambiguë, dis-le. 
```

**Réponse obtenue :**

L'IA a bien résumé nos règles . Elle a aussi relevé 6 points qu'elle trouvait ambigus : la liste des statuts, la période à appliquer aux autres fichiers, le format de cout_total, le libellé du client 9999, le coût d'acquisition des commandes annulées et le traitement des retours.


**Ce que j'ai changé / relancé :**

On a vérifié ses remarques dans les données. On a ajouté des règles dans contexte.md pour les statuts, la période des autres fichiers, les dates impossibles (30 février, 31 avril, 31 juin), le format des montants et le coût d'acquisition des annulées. On a aussi harmonisé le libellé « client inconnu ». Il avait raison sur les retours : notre définition du CA ne disait pas s'ils étaient déduits. On a ajouté la règle (les retours ne sont pas déduits du CA, ils sont analysés à part dans l'axe qualité). Ensuite, on a relancé opencode pour qu'il relise le fichier.

---

### Prompt 3 — Vérification d'un chiffre

**Prompt :**

```
Remplis requetes/q07-comparaison-csv-duckdb.md en suivant le gabarit de requetes/README.md et les règles de contexte.md.
Question : obtient-on le même résultat en interrogeant les CSV et la base DuckDB ?
Calcule le même indicateur deux fois : le nombre de lignes et le CA selon contexte.md. Une fois avec FROM 'donnees/ventes.csv', une fois avec FROM ventes dans la base.
Compare aussi le type des colonnes montant_vente et date_key dans les deux voies (DESCRIBE). Explique tout écart, même petit.
Exécute réellement les deux requêtes avec duckdb. Reste concis.
```

**Réponse obtenue :**

Aucun écart entre les deux voies : 8 779 lignes brutes, 7 998 lignes retenues et 874 240,16 € de CA des deux côtés. `montant_vente` est lu comme du texte (VARCHAR) et `date_key` comme un entier (BIGINT) dans les deux cas. Une comparaison ligne à ligne (EXCEPT ALL) ne trouve aucune différence.

**Ce que j'ai changé / relancé :**

Rien à relancer. On a vérifié que le CA de 874 240,16 € était bien le même que dans q01, et on l'a fait recalculer de façon indépendante en dehors de DuckDB : même résultat. Ce contrôle confirme que toutes nos requêtes donnent le même chiffre, qu'elles partent des CSV ou de la base.

---

### Prompt 4 — Correction après une erreur

**Prompt :**

```
Dans requetes/q06-cout-qualite.md, la lecture dit que les retours sont « l'équivalent de 31 % de la marge ». Ce raisonnement est faux : un remboursement n'est pas de la marge perdue, car le produit revient. On ne sait pas s'il est remis en vente. Corrige la lecture : présente séparément le montant remboursé (part du CA) et le coût de traitement (perte certaine), et explique en une phrase pourquoi on ne peut pas calculer la marge réellement perdue avec nos données. Ne change pas les chiffres, seulement la lecture.
```

**Réponse obtenue :**

L'IA a corrigé la lecture de q06 sans changer les chiffres. Elle présente maintenant séparément le montant remboursé (82 380,18 €, soit 9,42 % du CA) et le coût de traitement (5 525,56 €, soit 0,63 % du CA). Le remboursement, c'est du CA rendu au client, mais pas une perte sèche puisque le produit revient. Le coût de traitement, lui, est une perte certaine. Elle explique que la perte réelle se situe entre le seul coût de traitement et le remboursement plus le traitement, parce qu'aucun fichier ne dit si le produit retourné est remis en vente. Elle a aussi vérifié que la phrase des « 31 % de la marge » n'apparaissait plus nulle part.

**Ce que j'ai changé / relancé :**

Rien à relancer. On a vérifié que 9,42 % + 0,63 % redonnait bien les 10,06 % du CA de départ (à l'arrondi près) et que les montants n'avaient pas bougé. On a noté qu'il faudra éviter cette comparaison avec la marge dans le rapport.

---

### Prompt 5 — Mise en forme pour le comité

**Prompt :**

```
Rédige le rapport final dans rapport/index.html en suivant .opencode/agents/redacteur.md. Utilise uniquement les chiffres de requetes/ et contexte.md, et cite le fichier qXX pour chaque constat.

Nos constats :
1. CA +21 % entre 2024 et 2025, mais taux de marge en baisse (33,1 % → 32,2 %) (q02).
2. Smartphones et Ordinateurs : 26 % du CA pour 14 % de la marge (q03).
3. Paid search : 80 % du coût d'acquisition pour 22 % du CA ; email : 29 % du CA pour un coût quasi nul (q05).
4. Le mobile convertit 2,3 fois moins bien que le web (q04).
5. Retours : 10 % du CA remboursé, 19,5 % pour les Ordinateurs (q06). Ne compare pas les retours à la marge.

Nos recommandations, à ne pas modifier : 1. réduire le paid search et renforcer l'email ; 2. simplifier le paiement mobile ; 3. analyser les retours d'ordinateurs avec le fournisseur.

Ajoute 2 graphiques simples en HTML/SVG, sans bibliothèque : conversion web/mobile et coût d'acquisition par source.
```

**Réponse obtenue :**

L'IA a produit `rapport/index.html` : un titre qui porte le message (« Le CA progresse de 21 %, mais la marge suit moins vite : trois leviers pour la protéger »), 4 chiffres clés, un résumé exécutif de 5 lignes, la méthode avec le tableau des anomalies et les limites, nos 5 constats avec leur fichier qXX, 2 graphiques en SVG (coût d'acquisition et CA par source, conversion web / mobile), nos 3 recommandations, la feuille de route IA et la section « ce qu'il ne faut pas confier à l'IA ». Elle a aussi corrigé une formulation de notre prompt : nous avions écrit « 10 % du CA remboursé », alors que 10,06 % correspond au coût total des retours (9,42 % remboursés et 0,63 % de traitement).

**Ce que j'ai changé / relancé :**

On a relu tout le rapport et vérifié chaque chiffre contre les fichiers de requetes/. Les responsables et échéances des recommandations sont des propositions de l'IA, signalées comme « à valider par le comité » : on les a gardées comme telles. On a ensuite fait relire le rapport par le challenger. Il n'a trouvé aucun chiffre faux, mais plusieurs conclusions qui allaient plus loin que les données : « réduire le paid search » sans connaître sa marge, une recommandation mobile basée sur les données de trafic jugées suspectes, une recommandation sur les ordinateurs basée sur 14 retours sans connaître leur motif, et les commandes annulées comptées comme des « anomalies ». On a fait calculer les vérifications manquantes dans requetes/q08-verifications-complementaires.md (le paid search reste rentable avec 37 777 € de marge après acquisition ; 8 retours d'ordinateurs sur 14 sont des produits défectueux). Le groupe a ensuite revu les 3 recommandations (optimiser le paid search au lieu de le réduire, mesurer le tunnel mobile avant d'investir, séparer défauts fournisseur et erreurs de commande), et on a fait corriger le rapport en conséquence. On a ensuite fait relire le rapport par le challenger avant de le rendre.

---

## Les rôles

| Rôle | Description initiale | Modifiée ? | Pourquoi ? | Effet observé |
|---|---|---|---|---|
| `orchestrateur` | Coordonne l'équipe, confie les calculs à l'analyste et fait passer le résultat au challenger | non | Ses instructions correspondaient à ce qu'on voulait | Au Prompt 2, il a relevé 6 points ambigus dans nos règles, ce qui nous a fait compléter contexte.md. Pour la q01, il a bien fait travailler l'analyste puis le challenger. |
| `analyste` | Interroge les données, donne la requête exacte et signale les incohérences | non | Ses consignes (toujours donner la requête et la source, ne jamais estimer) étaient déjà celles de la consigne | Il a signalé de lui-même des problèmes qu'on ne lui demandait pas : commandes partielles, remise en pourcentage, taux de trafic trop stables. Après le passage à Claude Code, on a recopié ses consignes dans nos prompts. |
| `redacteur` | Rédige le rapport HTML pour le comité de direction | non | Ses consignes reprenaient déjà tout le contenu exigé du rapport (résumé de 5 lignes, constats avec preuve, recommandations avec KPI, feuille de route IA) et lui interdisaient d'inventer ou d'estimer un chiffre | Il a respecté nos constats et nos recommandations sans les modifier, et cité un fichier qXX pour chaque chiffre. Il a même corrigé une erreur de formulation dans notre propre prompt (le « 10 % du CA remboursé »). Il a par contre proposé lui-même les responsables et les échéances, qu'on a dû garder comme simples propositions. |
| `challenger` | Cherche ce qui ne tient pas, sans pouvoir modifier ni exécuter | non | Son interdiction de modifier les fichiers nous semblait importante : il conteste, il ne corrige pas | Sur la q01, il a eu raison sur 3 points (dont le « CA fictif » des doublons, voir Erreur 1) et tort sur 1 point. Ses propres chiffres contenaient aussi une petite erreur (7,50 €) : même le contrôleur doit être vérifié. Sur le rapport, il a été le rôle le plus utile : aucun chiffre faux, mais il a montré que nos 3 recommandations allaient plus loin que leurs preuves, ce qui nous a fait ajouter q08 et revoir les recommandations. |

---

## Les 2 erreurs attrapées

### Erreur 1 — Une erreur de chiffre

- **Contexte / prompt :** calcul du CA total étape par étape (q01)
- **Réponse de l'IA :** elle affirmait que les doublons représentaient 18 747,58 € de « CA fictif »
- **Comment je l'ai détectée :** le challenger a contesté ce chiffre et on a vérifié en regardant ce que devenaient les 172 lignes en double : 8 étaient des commandes annulées et 2 étaient hors période ou sur une date impossible. Elles auraient donc été retirées de toute façon.
- **Correction :** le vrai CA fictif dû aux doublons est de 18 038,28 €. Les 709,30 € restants n'auraient jamais été comptés dans le CA.
- **L'impact :** le CA final ne change pas (874 240,16 €), mais l'explication de l'écart dans le rapport aurait été fausse de 709,30 €
- **Ce que j'ai appris :** un écart entre deux étapes ne veut pas dire que tout l'écart vient de cette étape, il faut aussi regarder les lignes retirées

### Erreur 2 — Une erreur de raisonnement

- **Contexte / prompt :** calcul du coût des retours par motif et par catégorie (q06).
- **Réponse de l'IA :** les retours coûtent 87 905,74 € (10,06 % du CA), ce qui serait « l'équivalent de 31 % de la marge ».
- **Comment je l'ai détectée :** en relisant la lecture de q06. Comparer un remboursement à la marge mélange deux choses : quand un client renvoie un produit, on lui rend son argent mais on récupère le produit. La marge réellement perdue dépend de ce que devient ce produit, et cette information n'est pas dans les données.
- **Correction :** on a demandé à l'IA de présenter séparément le montant remboursé (82 380,18 €, une partie du CA qui repart) et le coût de traitement (5 525,56 €, la seule perte certaine), sans les comparer à la marge (Prompt 4).
- **L'impact :** le rapport aurait affirmé que les retours font perdre près d'un tiers de la marge, ce qui n'est pas prouvé. La perte certaine est de 5 525,56 € ; le reste dépend de la revente des produits retournés.
- **Ce que j'ai appris :** un calcul juste peut mener à une conclusion fausse. Il faut vérifier que les deux chiffres qu'on compare mesurent bien la même chose.

---

## Ce que nous n'avons pas délégué

- **La définition du chiffre d'affaires.** L'IA nous a présenté les options et aidés à la formuler, mais c'est nous qui avons choisi : exclure les annulées (l'argent n'a jamais été encaissé), garder seulement 2024-2025 (les ventes du 15/11/2023 et du 15/01/2026 sont des journées isolées hors calendrier) et ne pas déduire les retours du CA (ils mesurent un problème de qualité, pas les ventes).
- **Les arbitrages sur les cas limites.** Quand l'IA nous a signalé une règle manquante (commandes partielles, coût d'acquisition des annulées, utilisation de la date d'`acquisition`), elle ne l'a pas tranchée elle-même : c'est nous qui avons décidé. Par exemple, on a choisi de ne pas utiliser la date d'`acquisition` pour récupérer les lignes à date anormale, parce qu'on ne peut pas prouver qu'elle est juste.
- **La vérification des chiffres.** On n'a repris aucun chiffre sans contrôle : chaque CA devait retomber sur celui de q01, et les chiffres principaux ont été recalculés de façon indépendante.
- **Le choix des constats et des recommandations.** À partir des résultats des 7 premières requêtes (q01 à q07 ; q08 à q11 sont venues ensuite, pour vérifier et compléter), l'IA nous a proposé une liste de constats possibles. On a retenu 5 constats (un ou plusieurs par axe) et choisi nous-mêmes les 3 recommandations. Dans le prompt du rapport, on a interdit à l'IA de les modifier.

---

## Ce que nous ferions différemment

- **Choisir l'outil en connaissant ses limites.** Le modèle gratuit d'opencode était très lent et son quota s'est épuisé après une seule requête. On a dû changer d'outil en cours de route.
- **Écrire toutes les règles avant de lancer la première requête.** Plusieurs règles (statuts, dates impossibles, commandes partielles, remise) ont été ajoutées au fil des réponses de l'IA. Si on avait exploré les données plus en profondeur au départ, on aurait évité des allers-retours.
- **Demander des fichiers plus courts.** La q01 fait plus de 15 000 caractères. Tout y est justifié, mais c'est long à relire. À partir de la q02, on a demandé à l'IA de rester concise.
- **Remplir le journal au fur et à mesure**, pour ne pas avoir à retrouver les prompts après coup.
