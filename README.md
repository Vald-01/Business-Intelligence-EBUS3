# Audit PixelShop — dossier de travail

**Commencez par lire [`CONSIGNE.md`](CONSIGNE.md).**

| Élément | Rôle |
|---|---|
| `CONSIGNE.md` | Le sujet, les livrables, les règles. |
| `donnees/` | Les sources. **On n'y touche jamais.** |
| `contexte.md` | La mémoire de l'analyse, à compléter. |
| `AGENTS.md` | La porte d'entrée lue automatiquement par l'équipe. |
| `.opencode/agents/` | Les quatre rôles, modifiables. |
| `requetes/` | Une question = un fichier. |
| `rapport/` | Le rapport final en HTML (un ou plusieurs fichiers) ; `brouillons/` pour les versions intermédiaires. |
| `journal_ia.md` | La trace de votre usage de l'IA. |

## Les deux commandes utiles

```bash
# ouvrir la base en lecture seule
duckdb -ui -readonly donnees/pixelshope_ia.duckdb
```

```sql
-- ou interroger les CSV directement
SELECT count(*) FROM 'donnees/ventes.csv';
```

## Le réflexe

> Vous modifiez `contexte.md` ou un rôle ? **Rouvrez une session.**
> Les fichiers d'agents sont lus au début d'une session.
