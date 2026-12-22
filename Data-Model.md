The core tables form a star schema, with a bridge table because one wine can contain several grapes.

```mermaid
erDiagram
  dim_wine ||--o{ fct_tastings : "tasted as"
  dim_wine ||--o{ bridge_wine_grape : "is made of"
  dim_grape ||--o{ bridge_wine_grape : "appears in"
  fct_tastings {
    varchar tasting_id PK
    varchar wine_key FK
    date tasted_on
    int rating
    decimal cost
  }
  dim_wine {
    varchar wine_key PK
    varchar producer
    varchar wine_name
    varchar varietal
  }
  bridge_wine_grape {
    varchar wine_key FK
    varchar grape FK
    double share
  }
  dim_grape {
    varchar grape PK
    varchar aromatic_character
    varchar style
  }
```

## Layers

| Layer | Models | Job |
|---|---|---|
| `raw` | `tastings`, `grape_guide` | Text exactly as logged |
| `staging` | `stg_tastings`, `stg_grapes`, `stg_grape_aliases` | Fix types and formats. No rows are dropped. |
| `intermediate` | `int_tastings_corrected` | Apply the documented corrections |
| | `int_grape_labels`, `int_wine_grapes` | Match labels to grapes and split blends |
| | `int_grape_flavors` | One row per grape per flavor |
| | `int_rated_wine_grapes` | Rated wines joined to their grapes, ready to score |
| `core` | `fct_tastings`, `dim_wine`, `dim_grape`, `bridge_wine_grape` | Clean tables for any question |
| `marts` | `palate_weights`, `grape_affinity`, `method_affinity`, `grape_scores` | Finished answers |

## Core tables

### fct_tastings
One row per wine per tasting, including wines that weren't rated.

| Column | Meaning |
|---|---|
| `tasting_id` | Unique ID |
| `wine_key` | Joins to `dim_wine` |
| `tasted_on` | Date. In the sample, always the first of the month. |
| `rating` | 1–5, or empty if not rated |
| `is_rated`, `is_liked` | Has a rating; has a rating of 4 or 5 |
| `buy_again` | The taster's own answer |
| `cost_paid`, `est_retail` | Price paid; typical shop price |
| `cost` | Price paid, or shop price if that's missing |
| `loaded_at` | When the row was loaded |

### dim_wine
One row per distinct wine. `wine_key` is a hash of the producer, name, varietal, vintage and age. The rest are `producer`, `wine_name`, `varietal`, `vintage_year`, `age_statement_years`, `country`, `region`, `sub_region` and `method`.

### dim_grape
One row per grape, or per style that acts like one, such as tawny port. It describes type, character, style, body, acidity, tannin and sweetness.

### bridge_wine_grape
One row per wine per grape. `share` is that grape's part of the blend, and each wine's shares add up to 1. `share_is_assumed` marks an equal split where the label gave no percentages.

**When you join through the bridge, weight by `share`.** Otherwise a three-grape blend counts three times. Wines whose label names no known grape have no rows here.

## Marts

| Table | One row per | Main columns |
|---|---|---|
| `palate_weights` | Signal, such as a style or a flavor | `signal_type`, `signal`, `n`, `avg_rating`, `weight` |
| `grape_affinity` | Grape already tried | `tastings`, `avg_rating`, `affinity`, `is_small_sample` |
| `method_affinity` | Winemaking method | `tastings`, `avg_rating`, `weight` |
| `grape_scores` | Grape in the guide, tried or not | `is_tried`, `structure_score`, `flavor_score`, `score` |
