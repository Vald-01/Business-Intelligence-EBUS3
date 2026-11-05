# Les requêtes — une question, un fichier

> **Une question posée aux données laisse toujours une trace écrite ici.**

Il n'y a pas d'exception. C'est ce dossier qui permet de répondre à la seule
question qui compte quand un chiffre est contesté :

> « D'où vient ce chiffre, et comment l'a-t-on obtenu ? »

C'est aussi ce qui rend le travail **refaisable** : trois semaines plus tard, on
relance les mêmes fichiers et on retrouve les mêmes résultats.

---

## Le gabarit — un fichier par question

Nommez vos fichiers `q01-...`, `q02-...` dans l'ordre où vous posez les questions.

```markdown
# Q01 — Quelle est la période couverte par les ventes ?

**Source** — CSV / base DuckDB

**La question** — ce qu'on cherche, en une phrase.

**La requête**
```sql
SELECT ...
```

**Le résultat**

| ... | ... |
|---|---|
| ... | ... |

**La lecture** — ce que ça nous dit, en deux lignes.

**La vérification** — comment on a contrôlé ce résultat (recalcul, autre source,
ordre de grandeur, jointure).

**L'impact** — si vous avez corrigé quelque chose : le résultat avant et après
la correction, et l'écart.
```

---

## L'exigence technique

Votre dossier doit contenir :

- au moins **3 requêtes sur les CSV**, par exemple :

  ```sql
  SELECT count(*) FROM 'donnees/ventes.csv';
  ```

- au moins **3 requêtes sur la base DuckDB**, par exemple :

  ```sql
  SELECT count(*) FROM ventes;
  ```

- au moins **1 fichier de comparaison** : le même indicateur calculé par les deux
  voies, avec l'écart expliqué s'il y en a un. Nommez-le par exemple
  `qXX-comparaison-csv-base.md`.

> 💡 **Pourquoi les deux ?** Parce qu'elles ne se comportent pas toujours de la
> même façon. Une colonne peut être lue comme du texte dans un CSV et comme un
> nombre dans une table — ou l'inverse. Comparer les deux est un contrôle, pas un
> exercice de style.

---

## Corriger sans modifier la source

« `donnees/` est en lecture seule » interdit de **modifier les fichiers**, pas de
**transformer les données pour l'analyse**. Une correction se fait dans la
requête, ou dans une vue/table de travail séparée.

Exemples génériques :

- **Type** : une colonne numérique stockée en texte.

  ```sql
  TRY_CAST(replace(ma_colonne, ',', '.') AS DOUBLE)
  ```

  Vérifiez toujours `count(*)` et `count(valeur_convertie)` : une conversion qui
  écarte des lignes en silence n'est pas une correction.

- **Casse / espaces** : `lower(trim(statut))`, `trim(segment)`,
  `upper(trim(ville))`.

- **Doublons** : `SELECT DISTINCT` ou
  `QUALIFY row_number() over (partition by vente_id order by ...) = 1`.

- **Clés orphelines** : `LEFT JOIN ... WHERE ... IS NULL` pour les compter avant
  de décider de les exclure.

- **Vue de travail** : créez `travail.duckdb` à côté de `donnees/`, jamais
  dedans.

  ```sql
  ATTACH 'travail.duckdb' AS travail;
  CREATE TABLE travail.ventes_propres AS
  SELECT ... FROM 'donnees/ventes.csv';
  ```

**Ce qui compte :** la correction est visible dans le fichier de requête, avec
l'anomalie, le nombre de lignes concernées et l'impact sur le résultat.

---

## Pourquoi ça vaut le coup

- **Le livrable citera ces fichiers.** Un constat sans fichier de requête n'a
  pas de preuve.
- **On voit les erreurs.** Une requête qui oublie une règle se lit : le filtre
  manquant est visible, noir sur blanc. Un chiffre faux, lui, ne se voit pas.
- **La requête est exécutable.** Si DuckDB est installé, vous pouvez la relancer
  vous-même sur les fichiers de `donnees/` et comparer avec ce que l'agent a
  annoncé. C'est la forme la plus solide de vérification : **le recalcul**.
- **Le challenger peut travailler.** Il n'a pas le droit d'exécuter de commandes,
  mais il sait lire : ces fichiers sont exactement ce dont il a besoin.
