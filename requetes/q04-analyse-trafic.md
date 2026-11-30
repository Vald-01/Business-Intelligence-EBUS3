# Q04 — Où le tunnel de conversion perd-il le plus de clients, et le mobile fait-il moins bien que le web ?

**Source** — CSV en direct : `FROM 'donnees/trafic.csv'` uniquement. Les mois retenus vont de 2024-01 à 2025-12, comme le prévoit `contexte.md`. La base DuckDB n'a pas été utilisée. Exécution avec DuckDB v1.5.5 (CLI), sans écrire dans `donnees/`. `trafic.csv` ne couvre que le site (web et mobile) : le magasin et la marketplace en sont absents. Dans ce fichier, « tous » veut donc dire web + mobile.

**La question** — Pour chaque canal et chaque année, quels sont les taux visite → panier, panier → commande et visite → commande ? À quelle étape la perte est-elle la plus forte ?

**La requête**

Les taux sont calculés comme un **ratio de sommes** (Σ ajouts ÷ Σ visites) et non comme une moyenne de taux mensuels : chaque visite pèse ainsi le même poids, quel que soit le mois.

```sql
WITH t AS (
    SELECT left(mois, 4) AS annee, trim(canal) AS canal, visites, ajouts_panier, commandes
    FROM 'donnees/trafic.csv'
    WHERE mois BETWEEN '2024-01' AND '2025-12'          -- mois au format texte AAAA-MM
)
SELECT coalesce(canal, 'tous') AS canal, coalesce(annee, '2024-2025') AS annee,
       sum(visites) AS visites, sum(ajouts_panier) AS ajouts_panier, sum(commandes) AS commandes,
       round(100.0 * sum(ajouts_panier) / sum(visites), 2)          AS taux_visite_panier_pct,
       round(100.0 * sum(commandes)     / sum(ajouts_panier), 2)    AS taux_panier_commande_pct,
       round(100.0 * sum(commandes)     / sum(visites), 2)          AS taux_visite_commande_pct,
       round(100.0 * (1 - sum(ajouts_panier) / sum(visites)), 1)    AS perte_etape1_pct,
       round(100.0 * (1 - sum(commandes) / sum(ajouts_panier)), 1)  AS perte_etape2_pct
FROM t
GROUP BY GROUPING SETS ((canal, annee), (canal), (annee), ())
ORDER BY canal NULLS LAST, annee NULLS LAST;
```

**Le résultat**

| Canal | Année | Visites | Ajouts panier | Commandes | Visite → panier | Panier → commande | Visite → commande |
|---|---|---:|---:|---:|---:|---:|---:|
| web | 2024 | 24 471 | 2 600 | 832 | 10,62 % | 32,00 % | 3,40 % |
| web | 2025 | 28 185 | 2 379 | 761 | 8,44 % | 31,99 % | 2,70 % |
| **web** | **2024-2025** | **52 656** | **4 979** | **1 593** | **9,46 %** | **31,99 %** | **3,03 %** |
| mobile | 2024 | 57 221 | 2 452 | 515 | 4,29 % | 21,00 % | 0,90 % |
| mobile | 2025 | 53 529 | 4 333 | 910 | 8,09 % | 21,00 % | 1,70 % |
| **mobile** | **2024-2025** | **110 750** | **6 785** | **1 425** | **6,13 %** | **21,00 %** | **1,29 %** |
| tous | 2024 | 81 692 | 5 052 | 1 347 | 6,18 % | 26,66 % | 1,65 % |
| tous | 2025 | 81 714 | 6 712 | 1 671 | 8,21 % | 24,90 % | 2,04 % |
| **tous** | **2024-2025** | **163 406** | **11 764** | **3 018** | **7,20 %** | **25,65 %** | **1,85 %** |

**La lecture**

- **La perte la plus forte est à la première étape.** Sur 100 visiteurs, 92,8 repartent sans rien mettre au panier. Ensuite, 74,3 % des paniers n'aboutissent pas à une commande. C'est vrai pour les deux canaux et les deux années.
- **Le mobile convertit moins bien que le web.** Sur 2024-2025, son taux visite → commande est de 1,29 % contre 3,03 %, soit 2,3 fois moins. Il fait moins bien les **24 mois sur 24**, alors qu'il apporte deux fois plus de visites.
- **L'écart se réduit nettement.** Le taux visite → panier du mobile passe de 4,29 % à 8,09 %, tandis que celui du web recule de 10,62 % à 8,44 %. En 2025, les deux canaux sont presque à égalité sur cette étape.
- **L'écart restant vient du panier.** Sur mobile, 79 % des paniers sont abandonnés contre 68 % sur web, et cet écart ne bouge pas d'une année à l'autre.

**La vérification**

1. **Qualité du fichier** : 48 lignes, soit 24 mois × 2 canaux. Aucun doublon (mois, canal), aucun mois hors période, aucune valeur vide, nulle ou négative. Les deux canaux sont écrits sans variante (`web`, `mobile`). Aucune ligne n'a plus d'ajouts que de visites, ni plus de commandes que d'ajouts.
2. **Ratio de sommes et moyenne des taux mensuels** : le taux visite → commande calculé en moyenne des taux mensuels donne 3,05 % sur web et 1,30 % sur mobile. Il est très proche du ratio de sommes (3,03 % et 1,29 %), donc la conclusion ne dépend pas de la méthode.
3. **Rapprochement avec `ventes.csv`** (après dédoublonnage, période, dates valides) :

   | Canal | Année | Commandes `trafic` | Commandes `ventes`, tous statuts | Commandes `ventes`, livrées |
   |---|---|---:|---:|---:|
   | mobile | 2024 | 515 | 512 | 479 |
   | mobile | 2025 | 910 | 906 | 853 |
   | web | 2024 | 832 | 827 | 779 |
   | web | 2025 | 761 | 755 | 718 |

   Les commandes de `trafic` correspondent aux **commandes passées, annulées comprises** (3 à 6 commandes d'écart). Elles ne correspondent pas aux commandes livrées. Les deux sources sont donc cohérentes en ordre de grandeur.

**L'impact** — `trafic.csv` n'a demandé aucune correction. Le filtre de période ne retire aucune ligne, car le fichier couvre exactement 2024-01 → 2025-12.

**Points d'attention**

- **Taux panier → commande quasi constants.** D'un mois à l'autre, ils varient entre 20,96 % et 21,05 % sur mobile, et entre 31,9 % et 32,1 % sur web. Une telle stabilité est peu réaliste : ces chiffres ressemblent à des données générées ou recalculées à partir d'un taux fixe, et non à des mesures. Les conclusions sur cette étape sont donc à prendre avec prudence. Seule l'étape visite → panier varie vraiment.
- **Règle absente de `contexte.md`** : le fichier ne dit pas si `trafic.commandes` inclut les commandes annulées. Le rapprochement suggère que oui. Si on croise `trafic` avec le CA (qui ne compte que les livrées), il faudra préciser ce point dans `contexte.md`.
  - **Suite donnée :** le groupe a retenu que les commandes de `trafic.csv` comptent les commandes passées, annulées comprises : on ne divise donc jamais le CA, qui ne compte que les livrées, par ces commandes. C'est écrit dans `contexte.md`, section « Les règles du métier », règle « Commandes de `trafic.csv` ».
