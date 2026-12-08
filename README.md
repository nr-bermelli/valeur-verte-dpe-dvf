# Valeur verte : décote des passoires thermiques et risque pour les crédits immobiliers

**Val-d'Oise (95), ventes 2022-2025 · DVF × DPE · SQL (DuckDB), Python, économétrie, Power BI**

Combien perd un logement classé F ou G au diagnostic de performance énergétique (DPE) par rapport à un logement équivalent classé D ? Et que risque une banque qui a financé ces logements si la décote se creuse avec les interdictions de location prévues par la loi Climat et résilience (G depuis 2025, F en 2028, E en 2034) ?

Projet personnel de Nour Bermelli (M2 Data, Économie et Transition, CY Cergy Paris Université). Il fait suite au projet [scoring crédit, Bâle IRB, IFRS 9 et stress test climatique](https://github.com/nr-bermelli/scoring-credit-bale-ifrs9-climat), dont il reprend les notions de LTV, LGD et perte attendue.

---

## Résultats clés

| | Résultat |
|---|---|
| **Décote G** | À logement comparable, un logement **G** se vend **11,8 % moins cher** qu'un D pour les appartements (IC 95 % : −14,7 à −8,8) et **9,9 % moins cher** pour les maisons (−11,6 à −8,2) |
| **Décote F** | **−5,2 %** pour les appartements comme pour les maisons |
| **Paradoxe brut** | Sans contrôles, l'écart est nul, voire positif (maisons G : +4,5 %) : les passoires sont plus anciennes, plus petites et mieux situées |
| **Rapprochement** | 25 048 ventes reliées à leur DPE sur 47 120 (53 %), par un identifiant d'adresse reconstruit, sans clé commune entre les deux bases |
| **Risque bancaire** | Les passoires représentent 12 % de l'encours simulé mais 100 % de la hausse des pertes. Avec un crédit octroyé à 100 % du prix, la seule décote estimée fait passer **63 % des crédits F et G** au-dessus de la valeur du logement |

![Décote selon l'étiquette DPE](reports/figures/05_decote_par_etiquette.png)

---

## Données

| Source | Contenu | Accès |
|---|---|---|
| **DVF géolocalisées** (Etalab, data.gouv.fr) | Ventes immobilières du Val-d'Oise, 2022 à 2025 : 174 956 lignes | Fichiers téléchargés par code (`files.data.gouv.fr/geo-dvf`) |
| **DPE logements existants depuis juillet 2021** (ADEME) | 274 355 DPE du Val-d'Oise, 28 colonnes retenues | API data-fair de l'ADEME, filtre sur le département, pagination |

Les données brutes et la base DuckDB ne sont pas versionnées (`data/` est dans le `.gitignore`). Les notebooks les retéléchargent : le projet est entièrement reproductible.

---

## Méthode

| Étape | Notebook | Contenu |
|---|---|---|
| 1. Collecte et chargement SQL | `01_chargement_sql` | Téléchargement DVF, API ADEME paginée, chargement dans DuckDB, contrôles |
| 2. Nettoyage DVF | `02_nettoyage_dvf` | Une ligne par vente, ventes d'un seul logement, filtre des prix aberrants |
| 3. Rapprochement DVF × DPE | `03_rapprochement` | Identifiant BAN reconstruit, critères de surface et de date, contrôle de l'ambiguïté et de la représentativité |
| 4. Descriptif | `04_descriptif` | Prix par étiquette, facteurs confondants, passoires par commune |
| 5. Modèle hédonique | `05_modele_hedonique` | Régression à effets fixes, progression des contrôles, robustesse |
| 6. Risque bancaire | `06_risque_transition_bancaire` | Portefeuille simulé, LTV, LGD, perte attendue, sensibilité |
| 7. Export Power BI | `07_export_powerbi` | Tables pour le rapport interactif |

Le machine learning (gradient boosting comparé à un modèle économétrique) est traité dans le projet scoring crédit et n'est pas repris ici.

### Nettoyage : journal des filtres

Une vente DVF occupe plusieurs lignes (logement, cave, parking, parcelles), et son prix est répété sur chacune. Les ventes sont d'abord résumées en une ligne par mutation.

| Filtre | Ventes restantes |
|---|---|
| Toutes les mutations | 69 246 |
| Nature = Vente (exclut VEFA, adjudications, échanges, expropriations, terrains à bâtir) | 60 158 |
| Un seul logement (appartement ou maison) | 48 820 |
| Sans local professionnel | 48 100 |
| Prix connu | 48 086 |
| Surface renseignée | 48 082 |
| Prix au m² entre le 1er et le 99e centile, par type de bien | **47 120** |

Les ventes avec cave ou parking sont conservées (60 % des ventes d'un seul logement). La présence d'une dépendance est une variable de contrôle du modèle.

### Rapprochement sans clé commune

DVF et DPE n'ont aucun identifiant commun, et leurs adresses sont écrites différemment (`BD DE LA REPUBLIQUE` d'un côté, `Boulevard de la République` de l'autre). Plutôt qu'une comparaison approximative de textes, le projet **reconstruit l'identifiant de la Base Adresse Nationale** à partir des codes de DVF :

```sql
code_commune || '_' || lower(adresse_code_voie) || '_' || lpad(CAST(adresse_numero AS VARCHAR), 5, '0')
-- ex. 95287_0111_00014, comparé à l'identifiant BAN du DPE
```

Les codes de voie des deux bases correspondent, ce qui donne une **jointure exacte**. Une vente et un DPE sont ensuite reliés s'ils ont :
- la même adresse ;
- le même type de logement ;
- une surface à ±10 % ;
- un DPE antérieur à la vente.

Parmi plusieurs candidats, on retient la surface la plus proche, puis le DPE le plus récent (`ROW_NUMBER`).

- **25 048 ventes rapprochées (53 %)** : de 50 à 83 % des appartements selon l'année, de 27 à 46 % des maisons. Le taux est plus bas en 2022, quand beaucoup de DPE étaient encore à l'ancien format.
- **Ambiguïté :** dans 26 % des cas, plusieurs logements de la même adresse ont une surface compatible et des étiquettes différentes. C'est surtout le cas dans les immeubles. L'analyse principale porte donc sur un **échantillon sûr de 18 449 ventes** (un seul candidat, ou des candidats de même étiquette). L'échantillon complet sert de test de robustesse.
- **Représentativité :** les appartements rapprochés sont identiques aux autres (prix médian de 3 261 contre 3 276 €/m²). Les maisons rapprochées sont un peu moins chères au m² (−8 %) et plus grandes.

---

## Résultats

### Le paradoxe des prix bruts

![Prix médian par étiquette](reports/figures/04_prix_m2_par_etiquette.png)

Sans contrôles, les passoires ne se vendent pas moins cher : les appartements G sont même 3 % plus chers au m² que les D. Trois facteurs confondants expliquent ce paradoxe :

| Appartements | D | G |
|---|---|---|
| Construits avant 1948 | 12 % | **61 %** |
| Surface médiane | 61 m² | **37 m²** (le prix au m² baisse avec la surface) |
| Prix moyen de la commune | 3 250 €/m² | **3 425 €/m²** |

Les passoires sont surtout du bâti ancien, souvent de petits logements, situés dans des communes plus chères (Enghien-les-Bains, La Frette-sur-Seine…). C'est un biais de variable omise, que le modèle corrige.

![Passoires par commune](reports/figures/04_passoires_par_commune.png)

### Modèle hédonique

$$\log(\text{prix/m}^2) = \beta_{\text{étiquette}} + \gamma\,\text{contrôles} + \alpha_{\text{commune}} + \delta_{\text{trimestre}} + \varepsilon$$

- **Estimation :** moindres carrés ordinaires, un modèle par type de bien, avec la référence D et les étiquettes A et B regroupées.
- **Contrôles :** log de la surface, nombre de pièces, période de construction, dépendance ; DPE généré à partir de l'immeuble (appartements) ; terrain (maisons).
- **Effets fixes :** commune et trimestre.
- **Écarts-types :** groupés par commune.
- **Lecture :** l'effet en % vaut exp(β) − 1.

**Progression de l'écart par rapport à D, à mesure que les contrôles sont ajoutés :**

| | Brut | + commune et trimestre | + caractéristiques |
|---|---|---|---|
| Appartement F | −3,7 % | −7,0 % | **−5,2 %** |
| Appartement G | +2,8 % | −3,1 % | **−11,8 %** |
| Maison F | +5,5 % | +0,6 % | **−5,2 %** |
| Maison G | +4,5 % | −0,5 % | **−9,9 %** |

Dans le modèle complet, l'écart suit parfaitement l'étiquette de A-B à G pour les deux types de bien, et tous les effets sont significatifs (p < 0,02). Le R² vaut 0,65 pour les appartements et 0,51 pour les maisons.

**Robustesse (décotes F / G) :**

| Variante | Appartements | Maisons |
|---|---|---|
| Échantillon sûr (principal) | −5,2 % / −11,8 % | −5,2 % / −9,9 % |
| Échantillon complet, avec les ambigus | −3,5 % / −8,4 % | −5,1 % / −9,8 % |
| Géocodage BAN fiable (score ≥ 0,5) | −5,2 % / −11,7 % | −4,2 % / −9,5 % |

La décote s'atténue sur l'échantillon complet des appartements, ce qui est cohérent avec une erreur de classement de l'étiquette. Elle est stable ailleurs.

### Risque de transition pour une banque

Chaque vente de l'échantillon sûr est supposée financée par un crédit : 18 449 crédits pour 3,75 Md€ d'encours, dont 12 % sur des logements F ou G.

| Hypothèse | Valeur |
|---|---|
| LTV à l'octroi | 80 % (sensibilité : 90 % et 100 %) |
| Durée, taux | 25 ans, 3 % fixe, encours au 31/12/2025 |
| Choc | décote supplémentaire sur F et G égale à 1 ; 1,5 ou 2 fois la décote estimée |
| Perte en cas de défaut | LGD = max(0, EAD − 0,8 × valeur) / EAD (décote de vente forcée de 20 %) |
| Perte attendue | PD × LGD × EAD, avec une PD de 1 % |

**Part des crédits F et G dont la dette dépasse la valeur du logement :**

| LTV à l'octroi | Décote estimée | × 1,5 | × 2 |
|---|---|---|---|
| 80 % | 0 % | 0 % | 3,8 % |
| 90 % | 1,2 % | 21,9 % | 43,0 % |
| **100 %** | **63,5 %** | **80,4 %** | **94,5 %** |

![Stress test](reports/figures/06_stress_ltv_passoires.png)

- **Le risque est concentré :** 12 % de l'encours porte toute la hausse des pertes.
- **L'apport est le premier rempart :** à 80 % de LTV, l'impact reste limité (LGD de 8,9 % sur les F et G dans le pire scénario).
- **Le surcoût plafonne :** dès que la dette dépasse la valeur de récupération du logement, chaque euro de valeur perdu devient un euro de perte. Le surcoût de perte attendue est donc identique avec un octroi à 90 % et à 100 %.

---

## Rapport Power BI

Rapport interactif en deux pages : une carte des passoires par commune, filtrable par type de bien, puis les décotes et le stress test.

![Power BI, carte](reports/figures/08_powerbi_carte.png)
![Power BI, décote et risque](reports/figures/08_powerbi_decote_risque.png)

---

## Limites

- **Association, pas causalité :** l'état général du logement (travaux, finitions) n'est pas observé, et une partie de la décote peut refléter des travaux autres que l'isolation.
- **Rapprochement partiel :** 53 % des ventes sont rapprochées, moins pour les maisons. Les maisons rapprochées sont un peu moins chères que les autres.
- **Les pertes du stress test sont un minimum :**
  - la PD est fixe, alors que les factures d'énergie pèsent davantage sur les ménages en passoire ;
  - le passage en stage 2 d'IFRS 9 (pertes sur la durée de vie) n'est pas modélisé ;
  - aucune baisse générale du marché n'est simulée ;
  - à l'inverse, le cautionnement, très répandu en France, partage la perte.

---

## Reproduire le projet

```bash
git clone https://github.com/nr-bermelli/valeur-verte-dpe-dvf.git
cd valeur-verte-dpe-dvf
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Exécuter ensuite les notebooks dans l'ordre, de `01` à `07`. Le notebook 01 télécharge les données (quelques minutes pour l'API ADEME).

```
├── notebooks/      # 01 à 07, une étape par notebook
├── reports/
│   ├── figures/    # graphiques et captures Power BI
│   ├── powerbi/    # tables et classeur Excel du rapport
│   └── *.csv       # résultats du modèle et du stress test
└── data/           # non versionné : données brutes et base DuckDB
```

## Compétences mobilisées

- **SQL (DuckDB) :** CTE, jointures multicritères, fonctions de fenêtre (`ROW_NUMBER`, `COUNT OVER`), `PIVOT`, expressions régulières, plusieurs centaines de milliers de lignes.
- **Collecte :** API REST paginée, téléchargements automatisés, projet reproductible.
- **Économétrie :** modèle hédonique, effets fixes, écarts-types groupés, biais de variable omise, erreur de classement, tests de robustesse.
- **Risque de crédit :** LTV, EAD, LGD, perte attendue, stress test, lien avec IFRS 9.
- **Power BI :** modèle sémantique, relations, Power Query, mesures DAX, carte Azure Maps.
- **Python :** pandas, statsmodels, matplotlib ; Git et GitHub.
