The sample is a real log kept in a spreadsheet over several years, so it's messy. The original text stays untouched in `raw`, and every change happens in a model or seed file you can read.

## Cleaned automatically

| Problem | Example | Result |
|---|---|---|
| Two date formats | `3/1/26` and `3/1/2026` | One date type |
| An age in the vintage column | `10` on a port | `age_statement_years = 10`, no vintage |
| A range of years | `2019-2020` | 2019 |
| Padded prices | <code>&nbsp;$ 16.99&nbsp;</code> | 16.99 |
| Lowercase countries | `france` | `France` |
| Different spellings | `Albariño`, `Albarino` | The same grape |
| Empty spreadsheet rows | Only an unticked checkbox | Skipped when loading |

## Corrected by hand

`seeds/tasting_corrections.csv` lists each fix and the reason for it:

- **Cerro col Sensi "Nobile"** counts as Sangiovese. Its label refers to the town of Montepulciano, not the grape.
- **Fontanille "Primard"** is left out because the same wine is logged twice.

That's why 220 logged wines become 219 rows in `fct_tastings`.

## Tested on every build

- IDs are unique and never empty.
- Every tasting links to a wine, and every blend links to a known grape.
- Ratings are 1–5.
- Blend shares add up to 1.
- Every written date can be read.
- A unit test feeds messy text through `stg_tastings` and checks the result.

## The warning you'll see

`buy_again_matches_rating` lists wines rated 4–5 but marked "don't buy again", or rated 1–2 but marked "buy again". The sample has nine. They may be deliberate, so this test warns without failing the build.

## Automated checks

GitHub Actions runs on every pull request and every push to `main`. It builds the project from scratch and runs `scripts/check_public_data.py`, which fails if private files are committed, or if the sample has an unapproved column or an exact date.
