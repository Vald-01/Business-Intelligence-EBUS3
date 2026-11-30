# Q07 — Obtient-on le même résultat en interrogeant les CSV et la base DuckDB ?

**Source** — Les deux voies, exécutées avec DuckDB v1.5.5 (CLI) :
- **CSV** : `FROM 'donnees/ventes.csv'`, lancé avec `duckdb` sans base ouverte ;
- **Base** : `FROM ventes` dans `donnees/pixelshope_ia.duckdb`, ouverte avec `duckdb -readonly`.

Aucune écriture dans `donnees/`.

**La question** — Le même indicateur (nombre de lignes et CA selon `contexte.md`) donne-t-il le même résultat sur les deux sources ? Les colonnes `montant_vente` et `date_key` ont-elles le même type ?

**La requête**

La requête est **identique** dans les deux voies. Seule la clause `FROM` change. Elle applique les règles de `contexte.md` comme en q01 :
- virgules remplacées par des points ;
- doublons de `vente_id` retirés ;
- statut uniformisé, seul `livree` est gardé ;
- période 2024-2025 ;
- dates impossibles exclues.

```sql
WITH source AS (
    SELECT vente_id, date_key, statut,
           TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM 'donnees/ventes.csv'          -- voie CSV  |  FROM ventes  -- voie base
    QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
)
SELECT count(*) AS lignes_dedup,
       count(*) FILTER (WHERE lower(strip_accents(trim(statut))) = 'livree'
                          AND date_key BETWEEN 20240101 AND 20251231
                          AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL) AS lignes_ca,
       round(sum(montant) FILTER (WHERE lower(strip_accents(trim(statut))) = 'livree'
                          AND date_key BETWEEN 20240101 AND 20251231
                          AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL), 2) AS ca
FROM source;

-- Types des colonnes
DESCRIBE SELECT * FROM 'donnees/ventes.csv';   -- voie CSV
DESCRIBE ventes;                                -- voie base

-- Comparaison ligne à ligne (toutes colonnes), dans les deux sens
SELECT 'csv sauf base' AS sens, count(*) FROM (SELECT * FROM 'donnees/ventes.csv' EXCEPT ALL SELECT * FROM ventes)
UNION ALL
SELECT 'base sauf csv', count(*) FROM (SELECT * FROM ventes EXCEPT ALL SELECT * FROM 'donnees/ventes.csv');
```

**Le résultat**

| Indicateur | CSV | Base DuckDB | Écart |
|---|---:|---:|---:|
| Lignes brutes | 8 779 | 8 779 | 0 |
| Lignes après dédoublonnage | 8 607 | 8 607 | 0 |
| Lignes retenues pour le CA | 7 998 | 7 998 | 0 |
| **CA (€)** | **874 240,16** | **874 240,16** | **0,00** |

| Colonne | Type, voie CSV | Type, voie base | Identique ? |
|---|---|---|---|
| `montant_vente` | `VARCHAR` | `VARCHAR` | ✅ |
| `date_key` | `BIGINT` | `BIGINT` | ✅ |

Les 12 autres colonnes ont aussi le même type dans les deux voies : `BIGINT` pour les clés et `quantite`, `VARCHAR` pour `statut`, `DOUBLE` pour les autres montants.

**La lecture** — **Aucun écart, même au centime.** La table `ventes` de la base est une copie fidèle de `ventes.csv`. Toutes les analyses q01 à q06 sont donc valables quelle que soit la source utilisée.

**La vérification**

1. **Comparaison ligne à ligne** avec `EXCEPT ALL`, dans les deux sens, sur les 14 colonnes : **0 ligne différente**. `EXCEPT ALL` tient compte des doublons, ce qui confirme que les 172 doublons existent aussi dans la base.
2. **Contenu de `montant_vente`** : les deux voies comptent **130 virgules**, 0 espace parasite et 0 valeur non convertible.
3. **Conversion naïve** : `TRY_CAST(montant_vente AS DOUBLE)`, sans remplacer la virgule, donne 941 289,04 € dans les deux voies au lieu de 954 007,24 €. Les deux voies se trompent donc **de la même façon** : 12 718,20 € perdus, comme décrit dans l'Anomalie 1 de `contexte.md`.
4. **Calcul en `DOUBLE` ou en `DECIMAL(18,2)`** : 954 007,24 € dans les deux cas. L'arrondi des nombres à virgule flottante ne crée aucun écart.

**L'impact** — Aucune correction n'a été nécessaire : l'écart CSV / base est de 0 ligne et 0,00 €.

**Pourquoi les types sont identiques, et dans quel cas ils pourraient différer**

- **`montant_vente` est lu comme du texte dans les deux voies.** Côté CSV, DuckDB devine le type de chaque colonne en lisant les données : à cause des 130 valeurs avec virgule (`76,83`), il choisit `VARCHAR`. La base a vraisemblablement été chargée depuis ce même CSV, donc elle a hérité du même type. Conséquence : **dans les deux voies, la conversion `replace(',', '.')` est obligatoire**.
- **`date_key` est un entier dans les deux voies** (`BIGINT` au format AAAAMMJJ), pas une date. `CAST(date_key AS DATE)` échoue dans les deux cas (voir la note technique de q01).
- **Limite** : ce résultat vaut pour DuckDB v1.5.5 avec ses réglages par défaut. Le type d'une colonne CSV est deviné, pas imposé. Un autre outil (Excel, pandas), un autre séparateur ou une autre version pourrait le lire différemment : par exemple, `montant_vente` en nombre avec les virgules perdues, ou `date_key` en date. La base, elle, a des types fixés une fois pour toutes. Pour garantir un résultat reproductible depuis le CSV, on peut imposer les types avec `read_csv('donnees/ventes.csv', types = {'montant_vente': 'VARCHAR', 'date_key': 'BIGINT'})`.
