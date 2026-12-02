# Dionisius Marcell

I build data pipelines and public datasets for Indonesian data. My work leans on boring, free infrastructure that runs unattended: a scheduled job, Parquet files, DuckDB, and tests that fail loudly instead of publishing bad data.

## Selected work

### [harga-pangan](https://github.com/v0rein/harga-pangan) — Indonesian food price archive · [live dashboard](https://v0rein.github.io/harga-pangan/)

**17,256,487** daily prices from Bank Indonesia's PIHPS, 2018-01-01 to today, across 21 commodities, four market tiers and 34 provinces. Updated every weekday by GitHub Actions; no server.

It joins producer prices to retail prices, which PIHPS publishes separately and never side by side, so the margin between farm and shop is directly queryable. It also keeps a revision log: when Bank Indonesia changes a price it already published, both values are kept instead of silently overwritten.

```sql
SELECT date, price_idr
FROM 'https://github.com/v0rein/harga-pangan/releases/download/data/price.parquet'
WHERE commodity_id = 'com_7' AND tier = 1 AND region_id = '0'
ORDER BY date DESC LIMIT 7;   -- reads the public file directly, no download
```

### [txn-stream](https://github.com/v0rein/txn-stream) — real-time transaction pipeline

Kafka (Redpanda) → Spark Structured Streaming → Apache Iceberg → dbt → Airflow, running on one laptop. It has data quality tests, a quarantine table for rejected records, and anomaly detection.

Measured on 137,371 rows: Iceberg compaction cut 87,283 small Parquet files to 2 and 694 snapshots to 1 with no row lost, which took the dbt build from 9m 10s to 11s.

### [bps-wilayah](https://github.com/v0rein/bps-wilayah) — BPS ↔ Kemendagri region-code bridge · [live lookup](https://v0rein.github.io/bps-wilayah/)

Indonesian government data uses two incompatible region-code systems. Joining on them silently returns the wrong place: in Jakarta five city codes are swapped between the two. This maps **92,767** regions across all four levels, down to villages, from BPS's own crosswalk.

Building it surfaced three defects in BPS's API, each caught because the pipeline refuses to guess:
- 23 regency codes lost a trailing zero (Klaten `33.10` arrived as `33.1`). They are repaired only where the region's own district codes prove the answer.
- A `0` placeholder meaning "no counterpart" is stored as unmapped, never filled in.
- Six villages listed twice with two different counterparts are stored unmapped, with both candidates recorded.

## Tools

Python · SQL · DuckDB · Apache Spark · Kafka · Apache Iceberg · dbt · Airflow · Parquet · GitHub Actions · Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/dionisiusmarcell/) · [dionisius.marcell.pi@gmail.com](mailto:dionisius.marcell.pi@gmail.com)
