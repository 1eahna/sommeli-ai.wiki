## Why it's built this way

**DuckDB instead of a cloud warehouse.** A few hundred rows don't need one, and anyone can clone the project and run it without an account.

**Load first, clean later.** The Python loader copies text without fixing it. Cleaning happens in dbt, where each step can be read and tested.

**A bridge table for blends.** The original script gave each wine one grape, so Grenache in a Syrah blend was never counted.

**Corrections in a file, not in the log.** Each fix is listed with its reason and can be undone by deleting a row.

**Match the old results first.** The scoring replaced a Python script. `legacy_scoring` copies its rules, and on the original data every weight matched and every score was within 0.2 points. The rules were changed only after that.

**An allowlist for public data.** The sample is built from approved columns only, so a new private column can't slip in unnoticed.

## Known limits

- Labels such as "Red Blend" name no grape, so those wines don't affect grape scores.
- Portuguese Malvasia is matched to the Croatian Malvasija Dubrovačka, which is only a rough fit.
- The sample grape guide is a simplified general description, not a reference work.
- No wine appears twice under exactly the same name and vintage, so `dim_wine` and `fct_tastings` currently have the same number of rows.

## Ideas for later

- Load straight from Google Sheets on a schedule
- Keep a history of rating changes with a dbt snapshot
- Use the tasting notes in scoring
- Publish the dbt documentation site with GitHub Pages
- Move to dbt v2
