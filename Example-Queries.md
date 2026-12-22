Run these from the project's main folder after a build. Paste each one as a single line.

**Favorite grapes, leaving out small samples**

```
dbt show --profiles-dir . --inline "select grape, tastings, round(avg_rating, 2) as avg_rating from {{ ref('grape_affinity') }} where not is_small_sample order by affinity desc" --limit 10
```

**What to try next**

```
dbt show --profiles-dir . --inline "select grape, round(score, 1) as score from {{ ref('grape_scores') }} where not is_tried order by score desc" --limit 10
```

**Which styles help or hurt**

```
dbt show --profiles-dir . --inline "select signal, round(n, 1) as n, round(weight, 2) as weight from {{ ref('palate_weights') }} where signal_type = 'style' order by weight desc" --limit 20
```

**Natural and skin-contact wines**

```
dbt show --profiles-dir . --inline "select method, tastings, round(avg_rating, 2) as avg_rating from {{ ref('method_affinity') }}"
```

**Loved wines at $20 or less**

```
dbt show --profiles-dir . --inline "select w.producer, w.wine_name, f.cost from {{ ref('fct_tastings') }} f join {{ ref('dim_wine') }} w using (wine_key) where f.rating = 5 and f.cost <= 20 order by f.cost" --limit 20
```

**Average rating by country**

```
dbt show --profiles-dir . --inline "select w.country, count(*) as wines, round(avg(f.rating), 2) as avg_rating from {{ ref('fct_tastings') }} f join {{ ref('dim_wine') }} w using (wine_key) where f.is_rated group by 1 having count(*) >= 5 order by 3 desc" --limit 20
```

You can also open `wine.duckdb` in any tool that supports DuckDB. The tables are in the `core` and `marts` schemas.
