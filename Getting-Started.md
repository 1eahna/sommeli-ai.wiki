You need Python and Git. The project is tested on Python 3.13. There's no database or cloud account to set up.

## 1. Get the code

```
git clone https://github.com/1eahna/sommeli-ai.git
cd sommeli-ai
python -m venv .venv
```

## 2. Turn on the environment

**Windows (Command Prompt)**

```bat
.venv\Scripts\activate
```

**Mac or Linux**

```bash
source .venv/bin/activate
```

## 3. Install, load and build

```
pip install -r requirements.txt
python scripts/load_raw.py
dbt build --profiles-dir .
```

`load_raw.py` copies the CSVs into a local file called `wine.duckdb`. `dbt build` then creates every table and runs every test.

The last line should read `PASS=53 WARN=1 ERROR=0`. The one warning is expected: see [[Data Quality]].

## 4. Look at a result

```
dbt show --profiles-dir . --inline "select grape, score from {{ ref('grape_scores') }} where not is_tried order by score desc" --limit 5
```

This lists the untried grapes most likely to suit the taster. There are more in [[Example Queries]].

## If something goes wrong

| Message | What to do |
|---|---|
| `dbt` is not recognized / command not found | The environment isn't on. Repeat step 2. |
| No `dbt_project.yml` or profile found | Go to the project's main folder and run the command again with `--profiles-dir .` |
| Table with name tastings does not exist | Run `python scripts/load_raw.py` first. |
| Could not set lock on file | Close whatever else has `wine.duckdb` open. |
