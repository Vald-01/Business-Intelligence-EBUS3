# Q11 — Le fichier clients est-il fiable, et peut-on retrouver le client 9999 ?

**Source** — Base DuckDB `donnees/pixelshope_ia.duckdb`, tables `clients` et `ventes`, ouverte en lecture seule (`duckdb -readonly`, DuckDB v1.5.5). Aucune écriture dans `donnees/`. **Seules les colonnes `client_key`, `ville` et `segment` de `clients` sont lues** : ni `nom` ni `email` (règle 8 de la consigne).

**La question** — Quelles anomalies contient `clients`, et quel est leur effet sur le CA retenu ? Les ventes du client inconnu (9999) peuvent-elles être rattachées à un vrai client ?

**La requête**

Le socle des ventes reprend les règles de q01 : virgules remplacées par des points, doublons de `vente_id` retirés, statut normalisé avec seul `livree` gardé, période 2024-2025, dates impossibles exclues.

```sql
CREATE TEMP VIEW ventes_propres AS
WITH s AS (
    SELECT vente_id, commande_id, client_key, date_key, statut,
           TRY_CAST(replace(trim(montant_vente), ',', '.') AS DECIMAL(18,2)) AS montant
    FROM ventes
    QUALIFY row_number() OVER (PARTITION BY vente_id ORDER BY date_key) = 1
)
SELECT * FROM s
WHERE lower(strip_accents(trim(statut))) = 'livree'
  AND date_key BETWEEN 20240101 AND 20251231
  AND try_strptime(CAST(date_key AS VARCHAR), '%Y%m%d') IS NOT NULL;

CREATE TEMP VIEW clients_min AS
SELECT client_key, ville, segment FROM clients;        -- pas de nom, pas d'email

-- A. Anomalies du fichier clients
SELECT count(*)                                                      AS clients,
       count(DISTINCT client_key)                                    AS cles_uniques,
       count(*) FILTER (WHERE ville IS NULL OR trim(ville) = '')     AS ville_vide,
       count(*) FILTER (WHERE ville = upper(ville) AND ville <> lower(ville)) AS ville_en_majuscules,
       count(DISTINCT ville) FILTER (WHERE ville = upper(ville) AND ville <> lower(ville)) AS villes_distinctes_en_majuscules,
       count(DISTINCT ville)                                         AS villes_brutes,
       count(DISTINCT upper(trim(ville)))                            AS villes_apres_normalisation,
       count(*) FILTER (WHERE segment <> trim(segment))              AS segment_avec_espace
FROM clients_min;

-- B. Segments avant / après trim
SELECT '[' || segment || ']' AS segment_brut, count(*) AS clients
FROM clients_min GROUP BY 1 ORDER BY 1;

-- C. Effet sur le CA retenu
SELECT 'ventes de clients a ville vide' AS cas, count(*) AS lignes, sum(montant) AS ca
FROM ventes_propres v JOIN clients_min c USING (client_key) WHERE c.ville IS NULL
UNION ALL
SELECT 'ventes de clients a segment avec espace', count(*), sum(montant)
FROM ventes_propres v JOIN clients_min c USING (client_key) WHERE c.segment <> trim(c.segment);

SELECT coalesce(trim(c.segment), 'client inconnu') AS segment, count(*) AS lignes, sum(montant) AS ca
FROM ventes_propres v LEFT JOIN clients_min c USING (client_key)
GROUP BY 1 ORDER BY 1;

-- D. Client 9999 : la commande a-t-elle d'autres lignes avec un vrai client ?
WITH vrais_clients AS (
    SELECT commande_id, count(DISTINCT client_key) FILTER (WHERE client_key <> 9999) AS nb
    FROM ventes GROUP BY commande_id
)
SELECT CASE nb WHEN 0 THEN 'commande entierement en 9999'
               WHEN 1 THEN 'un seul vrai client sur les autres lignes'
               ELSE 'plusieurs vrais clients' END AS cas,
       count(*) AS lignes, count(DISTINCT commande_id) AS commandes, sum(montant) AS ca
FROM ventes_propres JOIN vrais_clients USING (commande_id)
WHERE client_key = 9999
GROUP BY ROLLUP (1) ORDER BY 1 NULLS LAST;
```

**Le résultat**

*A. Anomalies du fichier clients (1 200 clients, 1 200 clés uniques)*

| Anomalie | Clients concernés | Détail |
|---|---:|---|
| Ville vide (NULL) | **24** | — |
| Ville écrite en majuscules | **35** | 19 villes différentes (`LILLE` à côté de `Lille`, `GENÈVE` à côté de `Genève`…) : 43 graphies pour 24 villes réelles |
| Segment avec un espace en fin de mot | **24** | `particulier ` (17), `pro ` (6), `vip ` (1) |

*B. Segments*

| Segment brut | Clients |
|---|---:|
| `[particulier]` | 866 |
| `[particulier ]` | 17 |
| `[pro]` | 222 |
| `[pro ]` | 6 |
| `[vip]` | 88 |
| `[vip ]` | 1 |

*C. Effet sur le CA retenu (874 240,16 €)*

| Cas | Lignes | CA (€) |
|---|---:|---:|
| Ventes de clients sans ville | 139 | 12 591,38 |
| Ventes de clients au segment mal écrit | 132 | 14 538,03 |

| Segment, après `trim` | Lignes | CA (€) |
|---|---:|---:|
| client inconnu (9999) | 121 | 11 618,02 |
| particulier | 3 731 | 382 273,11 |
| pro | 2 205 | 250 750,77 |
| vip | 1 941 | 229 598,26 |
| **Total** | **7 998** | **874 240,16** |

*D. Client 9999*

| Cas | Lignes | Commandes | CA (€) |
|---|---:|---:|---:|
| Un seul vrai client sur les autres lignes de la commande | **91** | 91 | **8 774,15** |
| Commande entièrement en 9999 | 30 | 30 | 2 843,87 |
| **Total** | **121** | **121** | **11 618,02** |

**La lecture**

- **Le fichier clients a trois défauts d'écriture.** Ils ne changent pas le CA total, mais ils faussent toute analyse par segment ou par ville si on ne les corrige pas.
- **Sans `trim`, une analyse par segment créerait 3 segments fantômes** et classerait mal 132 lignes de vente (14 538,03 €).
- **Une analyse par ville** devra passer par `upper(trim(ville))` et garder une ligne « ville inconnue » pour les 24 clients sans ville (12 591,38 € de CA). Le rapport ne fait aucune analyse par ville.
- **Le client 9999 peut probablement être retrouvé dans 91 cas sur 121 (8 774,15 €).** Dans ces commandes, toutes les autres lignes portent un seul et même vrai client. Pour les 30 autres, la commande entière est en 9999 : rien ne permet de retrouver le client.

**La vérification**

1. Les 4 segments après `trim` redonnent 7 998 lignes et 874 240,16 € : c'est le CA de q01.
2. Le client 9999 compte 121 lignes et 11 618,02 €, comme dans q08 (bloc D).
3. Aucune commande du client 9999 ne mélange plusieurs vrais clients : le cas « plusieurs vrais clients » ne sort pas.

**L'impact**

| Analyse | Sans correction | Avec correction |
|---|---|---|
| Nombre de segments | 6 graphies | 3 segments + « client inconnu » |
| Nombre de villes | 43 graphies + 24 vides | 24 villes + « ville inconnue » |
| CA total | 874 240,16 € | 874 240,16 € (inchangé) |

**Point d'attention — rattacher le client 9999.** On pourrait réattribuer les 91 lignes au client des autres lignes de leur commande. Ce n'est pas appliqué : `contexte.md` garde ces ventes sous « client inconnu », et l'effet porte seulement sur les analyses par segment (1 % du CA). **À faire trancher par le groupe.**
