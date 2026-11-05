# Journal IA — Audit PixelShop

> Ce journal n'est pas une formalité. C'est la preuve que vous avez **guidé**
> l'IA, et pas l'inverse.

---

## Membres et répartition

| Membre | Rôle dans le groupe | Ce qu'il a fait | Ce qu'il a vérifié |
|---|---|---|---|
| ... | ... | ... | ... |
| ... | ... | ... | ... |
| ... | ... | ... | ... |

---

## Modèle(s) utilisé(s)

[Quel modèle, quel outil, et pourquoi. Si vous en avez comparé deux, dites-le.]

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
[...]
```

**Réponse obtenue :**

[...]

**Ce que j'ai changé / relancé :**

[...]

---

### Prompt 3 — Vérification d'un chiffre

**Prompt :**

```
[...]
```

**Réponse obtenue :**

[...]

**Ce que j'ai changé / relancé :**

[...]

---

### Prompt 4 — Correction après une erreur

**Prompt :**

```
[...]
```

**Réponse obtenue :**

[...]

**Ce que j'ai changé / relancé :**

[...]

---

### Prompt 5 — Mise en forme pour le comité

**Prompt :**

```
[...]
```

**Réponse obtenue :**

[...]

**Ce que j'ai changé / relancé :**

[...]

---

## Les rôles

| Rôle | Description initiale | Modifiée ? | Pourquoi ? | Effet observé |
|---|---|---|---|---|
| `orchestrateur` | ... | oui / non | ... | ... |
| `analyste` | ... | oui / non | ... | ... |
| `redacteur` | ... | oui / non | ... | ... |
| `challenger` | ... | oui / non | ... | ... |

---

## Les 2 erreurs attrapées

### Erreur 1 — Une erreur de chiffre

- **Contexte / prompt :** [...]
- **Réponse de l'IA :** [...]
- **Comment je l'ai détectée :** [...]
- **Correction :** [...]
- **L'impact :** [ce que la correction change sur le chiffre, avant / après]
- **Ce que j'ai appris :** [...]

### Erreur 2 — Une erreur de raisonnement

- **Contexte / prompt :** [...]
- **Réponse de l'IA :** [...]
- **Comment je l'ai détectée :** [...]
- **Correction :** [...]
- **L'impact :** [ce que la correction change sur le chiffre, avant / après]
- **Ce que j'ai appris :** [...]

---

## Ce que nous n'avons pas délégué

[Listez ce que vous avez gardé humain, et pourquoi. Par exemple : la définition
du chiffre d'affaires, le choix des recommandations, la décision de publier un
chiffre, l'arbitrage entre deux options.]

---

## Ce que nous ferions différemment

[...]
