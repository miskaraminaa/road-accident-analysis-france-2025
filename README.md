# Road Safety Analytics - France 2025

**Interactive Tableau analysis of road traffic accidents in France using BAAC open data.**

[Explore the interactive Tableau story](https://public.tableau.com/app/profile/amina.miskar/viz/AccidentalitroutireenFranceAnalyse2025/AccidentalitroutireenFrance-2025)

## Overview

This project explores the spatial and temporal distribution of road accidents in France in 2025, the severity of accidents under different environmental conditions, the profiles of involved road users, and the vehicle and road categories represented in the data.

The work combines data modeling, interactive visualization, and data storytelling in Tableau Public.

## Research question

How do location, time, traffic conditions, and road-user characteristics help describe the frequency and severity of road accidents in France?

## Data

Source: French government open data, **BAAC Bases de données annuelles des accidents corporels de la circulation**, 2025 ([data.gouv.fr](https://www.data.gouv.fr/)).

Four related tables are used:

| Dataset | Content |
| --- | --- |
| `caract-2025.csv` | Accident date, time, location, lighting and weather |
| `lieux-2025.csv` | Road and infrastructure characteristics |
| `vehicules-2025.csv` | Involved vehicles and categories |
| `usagers-2025.csv` | Road-user characteristics and injury severity |

Accident identifiers link tables, while vehicle identifiers support relations between vehicles and users.

## Key indicators

The published Tableau story reports:

| Indicator | Value |
| --- | ---: |
| Road accidents involving injury | 55,093 |
| Fatal accidents | 3,323 |
| Road users involved | 126,376 |
| Road users killed | 3,515 |
| Hospitalized injured road users | 19,601 |
| Share of fatal accidents | 6.03% |

These figures come from the project's Tableau calculations and should be interpreted in the context of the BAAC data and its definitions.

## Interactive story

1. **Discover** : context, objectives, dataset, and key figures
2. **Territories** : spatial concentration, monthly trends, and day/hour patterns
3. **Severity** : lighting, weather, and the share of fatal accidents
4. **Road users** : age, sex, and injury severity
5. **Road networks** : vehicles, road categories, and accident severity
6. **Act** : findings, prevention directions, and methodological limitations

## Visualization gallery

The following nine charts are exported from the Tableau project. Explore the interactive story above for filters and tooltips.

### 1. Spatial and temporal analysis

**Geographic concentration of accidents**

![Geographic density](screenshots/01-geographic-density.png)

**Monthly accident trends**

![Monthly trends](screenshots/02-monthly-trends.png)

**Accident frequency by day and hour**

![Day and hour heatmap](screenshots/03-day-hour-heatmap.png)

### 2. Traffic conditions and severity

**Fatal accident share by lighting conditions**

![Lighting and severity](screenshots/04-lighting-severity.png)

**Accident frequency and severity by weather**

![Weather and severity](screenshots/05-weather-severity.png)

### 3. Road-user profiles

**Age and injury severity**

![Age and injury severity](screenshots/06-age-injury-severity.png)

**Injury severity by sex**

![Sex and injury severity](screenshots/07-sex-injury-severity.png)

### 4. Vehicles and road infrastructure

**Vehicle categories**

![Vehicle categories](screenshots/08-vehicle-categories.png)

**Accident frequency and severity by road type**

![Road types](screenshots/09-road-types.png)

## Selected findings

- Road accidents cluster around major urban areas, with pronounced activity in late afternoon.
- The displayed share of fatal accidents is higher at night without public lighting than in daylight (12.95% versus 5.24%).
- Passenger cars are the most represented vehicle category in the dataset.
- Comparing accident counts with fatality proportions reveals different patterns across road types.

These are descriptive associations, not proof of causation or individual risk. Interpretation requires caution, especially for categories with few observations.

## Methodology and limitations

- Tableau calculations and relationships connect the four BAAC tables.
- Maps, time series, heatmaps, stacked bars, and combined charts support exploration.
- Fatal-accident counts and deaths are different measures.
- No traffic exposure denominator (such as vehicle-kilometres) is available for direct comparisons of individual risk.
- Results describe recorded injury accidents in 2025, rather than all road incidents.

## Repository layout

```text
data/             # 2025 BAAC CSV files
documentation/    # Dataset definitions and methodological notes
tableau/          # Final packaged Tableau workbook
screenshots/      # Nine individual Tableau visualizations
README.md
.gitignore
```

## Tools

Tableau Public · Data visualization · Data modeling · Business Intelligence · Data storytelling

## Author

Miskar Amina - Academic data visualization project - Nantes Université, M1 ATAL (2026–2027).

## Acknowledgement

BAAC road accident datasets are published as French open data. Dataset definitions and applicable reuse conditions are provided by the original publisher.
