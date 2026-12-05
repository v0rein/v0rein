# Dionisius Marcell

Information Technology undergraduate at ITS Surabaya. I build data pipelines and the security and reliability checks around them. My work leans on boring, free infrastructure that runs unattended: a scheduled job, Parquet files, DuckDB, and tests and gates that fail loudly instead of publishing bad data or shipping a bad image.

## Selected work

### Security and reliability

#### [secure-batch-pipeline](https://github.com/v0rein/secure-batch-pipeline) — a data pipeline with a CI that actually blocks

Airflow, Spark and dbt (DuckDB) on one laptop, in hardened containers: read-only root filesystem, all capabilities dropped, memory caps, ports on loopback. CI runs gitleaks, Semgrep, Trivy, Checkov and actionlint as real gates, builds a CycloneDX SBOM and signs the images with keyless Cosign; the signature is verifiable by anyone with one command.

Each gate has a draft PR where a planted fault turns it red: a fake API key, a vulnerable dependency pin, a public-ACL Terraform change, a `shell=True`, an expired exception. Over seven days the pipeline processed 24,626,581 rows on a laptop. Exceptions to the scanners carry a reason and an expiry that CI checks. The AWS Terraform is written and statically checked, never applied; the README says so.

#### [fintech-incident-lab](https://github.com/v0rein/fintech-incident-lab) — one scripted incident, end to end

A small Go money-transfer API on a local Kubernetes (kind) cluster, with one planted and labelled weakness. A script exploits it, and the lab measures what stops, detects and recovers from it:

- **Admission (Kyverno):** an unsigned image and a privileged pod are both refused, each by a different policy with its own reason.
- **Runtime (Falco):** the injected shell is flagged 0.018 s after it starts. The stock Falco rule would have stayed silent, because it needs a TTY.
- **Network:** the compromised pod's outbound connection works before the NetworkPolicy and times out after it.
- **SRE:** a CPU burn makes the API slow without any 5xx, which the latency alert catches. Recovery swaps in the fixed image by signed digest, rotates the database password and kills the old sessions: 42.9 s of work, and 550 s until the SLO signals were back inside budget, most of that being a scripted wait and the 5-minute SLO window draining.

It comes with a blameless postmortem and an ISO 27001 Annex A mapping where every row lists what the control does *not* show. A single run on one laptop, with a script as the responder. The cloud-identity stage is not proven: no cloud resource exists, and the README says so.

### Data

#### [harga-pangan](https://github.com/v0rein/harga-pangan) — Indonesian food price archive · [live dashboard](https://v0rein.github.io/harga-pangan/)

**17,256,487** daily prices from Bank Indonesia's PIHPS, 2018-01-01 to today, across 21 commodities, four market tiers and 34 provinces. Updated every weekday by GitHub Actions; no server.

It joins producer prices to retail prices, which PIHPS publishes separately and never side by side, so the margin between farm and shop is directly queryable. It also keeps a revision log: when Bank Indonesia changes a price it already published, both values are kept instead of silently overwritten.

```sql
SELECT date, price_idr
FROM 'https://github.com/v0rein/harga-pangan/releases/download/data/price.parquet'
WHERE commodity_id = 'com_7' AND tier = 1 AND region_id = '0'
ORDER BY date DESC LIMIT 7;   -- reads the public file directly, no download
```

#### [txn-stream](https://github.com/v0rein/txn-stream) — real-time transaction pipeline

Kafka (Redpanda) → Spark Structured Streaming → Apache Iceberg → dbt → Airflow, running on one laptop. It has data quality tests, a quarantine table for rejected records, and anomaly detection.

Measured on 137,371 rows: Iceberg compaction cut 87,283 small Parquet files to 2 and 694 snapshots to 1 with no row lost, which took the dbt build from 9m 10s to 11s.

#### [bps-wilayah](https://github.com/v0rein/bps-wilayah) — BPS ↔ Kemendagri region-code bridge · [live lookup](https://v0rein.github.io/bps-wilayah/)

Indonesian government data uses two incompatible region-code systems. Joining on them silently returns the wrong place: in Jakarta five city codes are swapped between the two. This maps **92,767** regions across all four levels, down to villages, from BPS's own crosswalk.

Building it surfaced three defects in BPS's API, each caught because the pipeline refuses to guess:
- 23 regency codes lost a trailing zero (Klaten `33.10` arrived as `33.1`). They are repaired only where the region's own district codes prove the answer.
- A `0` placeholder meaning "no counterpart" is stored as unmapped, never filled in.
- Six villages listed twice with two different counterparts are stored unmapped, with both candidates recorded.

## Tools

Python · SQL · Go · DuckDB · Apache Spark · Kafka · Apache Iceberg · dbt · Airflow · Parquet · Docker · Kubernetes (kind) · Kyverno · Falco · Prometheus · Terraform · Trivy · Semgrep · Cosign · GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/dionisiusmarcell/) · [dionisius.marcell.pi@gmail.com](mailto:dionisius.marcell.pi@gmail.com)
