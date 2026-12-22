Every weight comes from the ratings in the log. Nothing about the taster's preferences is written into the code, so new ratings change the results on the next build.

## Small samples count for less

One 5-star bottle isn't proof of a favorite. Each group's average is pulled toward the overall average, and the pull is stronger when there are few wines:

```
weight = n / (n + k) × (group average − overall average)
```

`k` is 5 for styles and methods, and 3 for single grapes. A positive weight means the taster tends to like it.

**Example:** nine natural wines average 2.0, and all rated wines average about 3.27.

```
9 / (9 + 5) × (2.0 − 3.27) = −0.82
```

## Blends are split

A wine that is 70% Syrah and 30% Grenache adds 0.7 of a tasting to Syrah and 0.3 to Grenache. That's why `n` can be a fraction.

## Flavors

Each grape in the guide has a list of typical flavors. A flavor's weight is:

```
its share of all flavors in liked wines (4–5)
  − its share of all flavors in disliked wines (1–2)
```

A flavor needs at least four liked or disliked wines behind it. These are the grape's typical flavors, not the taster's own notes, which aren't used in scoring yet.

## The final score

```
score = 3 × (character weight + style weight) + flavor score
```

The flavor score is capped at ±2. Fortified wines use their own weight in place of character and style, so a love of tawny port doesn't inflate red wine scores.

Scores are for ranking grapes against each other. They aren't predicted ratings.

## Settings

These are in `dbt_project.yml`, under `vars`:

| Setting | Default | Effect |
|---|---|---|
| `shrink_k` | 5 | Higher means more caution about styles and methods |
| `grape_shrink_k` | 3 | The same, for single grapes |
| `flavor_min_count` | 4 | Wines needed before a flavor counts |
| `flavor_scale` | 30 | Turns flavor weights into points |
| `flavor_cap` | 2.0 | The most flavor can add or subtract |
| `structure_scale` | 3 | How much character and style count |
| `legacy_scoring` | false | Uses the original script's rules: one grape per wine, no corrections |

To try a different value once:

```
dbt build --profiles-dir . --vars "{shrink_k: 10}"
```

## Limits

- Many groups have only a few wines. Check `tastings` or `n` before trusting a weight.
- The weights aren't tested for statistical significance.
- It scores grapes, so it can't tell a great producer from a poor one.
