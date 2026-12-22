**sommeli-ai** turns a personal wine log into a palate profile: what the taster likes, what they don't, and which grapes to try next. It's a small data engineering project built with dbt and DuckDB, and it runs entirely on your own computer.

```mermaid
flowchart LR
  A[Wine log and<br>grape guide CSVs] --> B[raw]
  B --> C[staging]
  C --> D[intermediate]
  D --> E[core]
  E --> F[marts]
```

## Pages

| Page | Read it to |
|---|---|
| [[Getting Started]] | Install it and run it on the sample data |
| [[Use Your Own Data]] | Load your own wine log |
| [[Data Model]] | See the tables, their columns and how they join |
| [[How Scoring Works]] | Understand the weights and scores |
| [[Data Quality]] | See what gets cleaned, corrected and tested |
| [[Example Queries]] | Get answers out of it |
| [[Design Decisions]] | Learn why it's built this way, and what's next |

## What the sample data says

The sample is a real log of 220 wines, 189 of them rated from 1 (hated) to 5 (loved).

- **Tawny port** is the clearest favorite: five tasted, all rated 5.
- **Sauvignon Blanc** averages 4.2 over six wines.
- **Pinot Noir** averages 2.0 over six wines.
- **Natural wines** average 2.0 over nine wines.

These are one person's ratings, and most grapes have only a few wines behind them.
