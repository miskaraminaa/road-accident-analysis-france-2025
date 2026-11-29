# Accidentalité routière en France — Analyse 2025

**Analyse interactive des accidents corporels de la circulation à partir des données ouvertes BAAC, réalisée avec Tableau Public.**

[Explorer l’histoire interactive sur Tableau Public](https://public.tableau.com/app/profile/amina.miskar/viz/AccidentalitroutireenFranceAnalyse2025/AccidentalitroutireenFrance-2025)

## Présentation du projet

Ce projet étudie la répartition spatiale et temporelle des accidents routiers en France en 2025, leur gravité selon les conditions de circulation, les profils des usagers impliqués ainsi que les catégories de véhicules et de routes.

Il associe modélisation des données, visualisation interactive et narration visuelle pour faciliter la compréhension des enjeux de sécurité routière.

## Problématique

Comment la localisation, le moment, les conditions de circulation et les profils des usagers permettent-ils de caractériser la fréquence et la gravité des accidents routiers en France ?

## Données utilisées

Source : **Bases de données annuelles des accidents corporels de la circulation (BAAC), année 2025**, disponibles sur [data.gouv.fr](https://www.data.gouv.fr/).

| Fichier | Contenu |
| --- | --- |
| `caract-2025.csv` | Date, heure, localisation, luminosité et météo |
| `lieux-2025.csv` | Caractéristiques des routes et infrastructures |
| `vehicules-2025.csv` | Véhicules impliqués et catégories |
| `usagers-2025.csv` | Caractéristiques des usagers et gravité des blessures |

Les tables sont reliées par les identifiants d’accident et, pour les véhicules et usagers, par les identifiants de véhicule.

## Modélisation et relations entre les données

Le modèle logique Tableau repose sur quatre tables reliées, en conservant leurs niveaux de granularité respectifs : accident, lieu, véhicule et usager.

```mermaid
flowchart LR
    C["Caractéristiques"] ---|Num_Acc| L["Lieux"]
    C ---|Num_Acc| V["Véhicules"]
    V ---|"Identifiant du véhicule"| U["Usagers"]
```

| Relation | Clé logique | Objectif |
| --- | --- | --- |
| Caractéristiques — Lieux | Identifiant d’accident (Num_Acc) | Associer chaque accident à son infrastructure routière |
| Caractéristiques — Véhicules | Identifiant d’accident (Num_Acc) | Identifier les véhicules impliqués |
| Véhicules — Usagers | Identifiant de véhicule | Associer les usagers aux véhicules concernés |

Cette organisation permet de croiser les dimensions géographiques, temporelles, environnementales et humaines sans aplatir systématiquement les quatre tables dans une jointure physique unique. Le comptage distinct des identifiants d’accident est important pour éviter les doubles comptages lors des analyses impliquant plusieurs véhicules ou usagers.

Le schéma représente les relations logiques visibles dans Tableau ; les paramètres exacts des clés et des cardinalités sont à vérifier dans le classeur.

## Indicateurs clés

| Indicateur | Valeur |
| --- | ---: |
| Accidents corporels | 55 093 |
| Accidents mortels | 3 323 |
| Usagers impliqués | 126 376 |
| Usagers décédés | 3 515 |
| Blessés hospitalisés | 19 601 |
| Proportion d’accidents mortels | 6,03 % |

Ces chiffres proviennent des calculs Tableau du projet et doivent être interprétés selon les définitions des données BAAC.

## Parcours interactif

1. **Découvrir** — contexte, objectifs, données et chiffres clés.
2. **Territoires** — concentrations géographiques et tendances temporelles.
3. **Gravité** — luminosité, météo et proportion d’accidents mortels.
4. **Usagers** — âge, sexe et gravité des blessures.
5. **Réseaux** — véhicules, catégories de routes et gravité.
6. **Agir** — enseignements, pistes de prévention et limites.

## Galerie des visualisations

Les neuf graphiques suivants sont issus du projet Tableau. La version interactive permet d’explorer les filtres et les infobulles.

### 1. Analyse spatio-temporelle

**Concentration géographique des accidents**

![Concentration géographique](screenshots/01-geographic-density.png)

**Évolution mensuelle des accidents**

![Évolution mensuelle](screenshots/02-monthly-trends.png)

**Fréquence des accidents par jour et heure**

![Carte de chaleur temporelle](screenshots/03-day-hour-heatmap.png)

### 2. Conditions de circulation et gravité

**Proportion d’accidents mortels selon la luminosité**

![Luminosité et gravité](screenshots/04-lighting-severity.png)

**Fréquence et gravité selon la météo**

![Météo et gravité](screenshots/05-weather-severity.png)

### 3. Profil des usagers

**Usagers par âge et gravité des blessures**

![Âge et gravité des blessures](screenshots/06-age-injury-severity.png)

**Gravité des blessures selon le sexe**

![Sexe et gravité des blessures](screenshots/07-sex-injury-severity.png)

### 4. Véhicules et infrastructures routières

**Véhicules impliqués par catégorie**

![Catégories de véhicules](screenshots/08-vehicle-categories.png)

**Fréquence et gravité selon le type de route**

![Catégories de routes](screenshots/09-road-types.png)

## Principaux enseignements

- Les accidents se concentrent autour des grandes agglomérations, avec une fréquence marquée en fin de journée.
- La proportion d’accidents mortels observée la nuit sans éclairage public est supérieure à celle observée en plein jour (12,95 % contre 5,24 %).
- Les voitures particulières constituent la catégorie de véhicules la plus représentée.
- La comparaison des volumes d’accidents et des proportions d’accidents mortels révèle des différences selon les catégories de routes.

Ces associations descriptives ne démontrent ni causalité ni risque individuel. Les catégories comportant peu d’observations doivent être interprétées avec prudence.

## Méthodologie et limites

- Modélisation relationnelle des quatre tables BAAC et création de calculs dans Tableau.
- Exploration par cartes, séries temporelles, cartes de chaleur, barres empilées et graphiques combinés.
- Distinction entre le nombre d’accidents mortels et le nombre de personnes décédées.
- Absence de données d’exposition au trafic, notamment les kilomètres parcourus, nécessaires à une comparaison directe des risques individuels.
- Analyse limitée aux accidents corporels enregistrés en 2025, et non à l’ensemble des incidents routiers.

## Structure du dépôt

```text
data/             # Fichiers CSV BAAC 2025
documentation/    # Définitions et documentation méthodologique
tableau/          # Classeur Tableau final
screenshots/      # Neuf visualisations Tableau
README.md
.gitignore
```

## Outils et compétences mobilisés

Tableau Public · Analyse de données · Modélisation relationnelle · Visualisation de données · Informatique décisionnelle · Narration visuelle

## Auteure

**Amina Miskar** — Projet universitaire de visualisation de données, Nantes Université, Master 1 Informatique — ATAL (2026–2027).

## Source et réutilisation

Les données BAAC sont publiées en données ouvertes. Les définitions et conditions de réutilisation applicables sont fournies par le producteur des données.
