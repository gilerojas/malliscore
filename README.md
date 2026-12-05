# MalliScore

Across 13,028 starter outings, MalliScore V4 had higher split-half reliability than Game Score v2: .691 vs .573, measured on 520 pitcher-seasons with at least 10 starts.

![Distribution of MalliScore across starter outings](score-distribution.png)

MalliScore grades a completed start from 0 to 100. It asks how much of the line came from missing bats and controlling contact, alongside how well the pitcher kept runners and runs off the board and how deep he pitched.

## Run it

Use Python 3.13. The scoring module uses only the standard library.

```sh
python -m pip install -r requirements.txt
python -m pytest -q
```

With a compatible starter-outing parquet, put it at `research/study/malliscore_validation/outputs/outings_2024_2026.parquet` and run:

```sh
python research/study/malliscore_validation/recompute_article_stats.py
```

The validation dataset and upstream warehouse are excluded. See the [audit](research/study/malliscore_validation/article/FULL_SEASON_AUDIT_2026-08-15.md) for coverage and results. The V3 golden fixture keeps historical scores reproducible; V4 tests cover the current formula's behavior.

## Limits

This is a descriptive grade. The audit found no meaningful next-start forecasting gain over Game Score v2 on the outcomes tested. Follow-up: repeat the reliability check against a fresh, complete season.

[Mallitalytics](https://mallitalytics.com) · [MalliScore methodology](https://mallitalytics.com/analysis/malliscore-pitcher-profile)
