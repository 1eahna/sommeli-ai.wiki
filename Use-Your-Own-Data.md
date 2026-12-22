Your own files go in `data/private/`. Git ignores everything in that folder, so they won't be published by accident.

## 1. Copy the starting files

Copy these two into `data/private/`:

- `data/template/tastings.csv`
- `data/sample/grape_guide.csv`

## 2. Fill in your wines

Replace the example row. The `producer`, `varietal`, `wine_name` and `rating` columns must exist, but any cell can be empty.

| Column | What goes in it | Example |
|---|---|---|
| `tasting_id` | An ID you never change or reuse | `T0001` |
| `producer` | Who made it | `Example Cellars` |
| `varietal` | The grape or blend on the label | `Pinot Noir` |
| `vintage` | The year, or the age for an aged port | `2022` or `10` |
| `wine_name` | The name on the label | `Hillside Pinot Noir` |
| `country`, `region`, `sub_region` | Where it's from | `USA`, `Oregon`, `Willamette Valley` |
| `cost` | What you paid | `$24.00` |
| `tasted_on` | Month/day/year | `6/14/2026` |
| `buy_again` | `TRUE`, `FALSE` or empty | `TRUE` |
| `rating` | 1 hated, 2 disliked, 3 neutral, 4 liked, 5 loved | `4` |
| `tasting_notes` | Anything you like | `cherry and a little smoke` |
| `est_retail` | Typical shop price | `$26.00` |
| `method` | `Natural`, `Skin-contact` or `Natural + skin-contact`; otherwise empty | |

If you leave out `tasting_id`, wines are numbered by row, and those numbers change when rows move.

## 3. Load and build

```
python scripts/load_raw.py --data-dir data/private
dbt build --profiles-dir .
```

## 4. Teach it your labels

Three small files in `seeds/` hold the hand-written rules. Rerun `dbt build` after editing them.

| File | Use it when |
|---|---|
| `grape_aliases.csv` | A label should point to a grape in the guide |
| `blend_components.csv` | A label is a blend. Shares must add up to 1. |
| `tasting_corrections.csv` | One wine is wrong or duplicated. Remove the sample's rows first. |

To add a grape, add a row to your `grape_guide.csv`. Separate its flavors with commas.

## Sharing your log

```
python scripts/make_public_sample.py data/private/tastings.csv data/sample/tastings.csv
```

This keeps an approved list of columns and cuts dates to the month. Your options are:

- `--dates year` cuts dates to the year.
- `--include-notes` publishes your tasting notes. Read them first.
- `--remove "TEXT"` cuts a phrase from wine names, such as a shop or a person.

Regions and months together can still hint at where you traveled.
