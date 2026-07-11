# 🚕 CSV to Database Pipeline

An ETL pipeline that ingests NYC Yellow Taxi trip data from a public CSV source, cleans and validates it using Python and pandas, and loads it into a database — processing hundreds of thousands of rows in batches with full audit logging.

> Built as a portfolio project to demonstrate foundational Data Engineering skills: CSV ingestion, data cleaning, chunked processing for large files, batch loading, and pipeline auditing.

---

## 📐 Architecture

```
┌─────────────┐     ┌─────────────────────────────────────────────┐     ┌──────────────┐
│  Scheduler  │────▶│              ETL Pipeline                   │────▶│   Database   │
│  (daily)    │     │  Extract → Transform → Quality → Load       │     │  PostgreSQL  │
└─────────────┘     └─────────────────────────────────────────────┘     │  / SQLite    │
                           │                                             └──────────────┘
                    ┌──────▼──────┐
                    │  Public CSV │
                    │  (NYC TLC)  │
                    └─────────────┘
```

**Data flow:**
1. `scheduler.py` triggers the pipeline daily at midnight UTC
2. `fetch_csv.py` downloads the CSV from NYC Open Data
3. `clean_csv.py` reads in chunks, renames columns, casts types, filters bad rows
4. Quality checks validate nulls, negative fares, and row count
5. `load_to_db.py` batch-inserts into the database and logs the run to an audit table

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Language | Python 3.11 |
| Extract | `requests` + NYC Open Data CSV |
| Transform | `pandas` (chunked reading) |
| Load | `SQLAlchemy` (SQLite / PostgreSQL) |
| Scheduling | `schedule` |
| Database | SQLite (dev) · PostgreSQL (prod) |

---

## 📁 Project Structure

```
csv-pipeline/
│
├── extract/
│   └── fetch_csv.py          # Downloads CSV from public URL, saves to data/raw/
│
├── transform/
│   └── clean_csv.py          # Chunked reading, column renaming, type casting, outlier filtering
│
├── load/
│   └── load_to_db.py         # Batch inserts + audit logging to pipeline_runs table
│
├── sql/
│   └── create_tables.sql     # Schema for taxi_trips and pipeline_runs tables
│
├── data/
│   └── raw/                  # Downloaded CSVs stored here (gitignored)
│
├── pipeline.py               # Orchestrates Extract → Transform → Load
├── scheduler.py              # Runs pipeline.py daily at midnight UTC
├── requirements.txt
├── .env.example
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/hoangan-bonieeror/csv_database_pipeline.git
cd csv_database_pipeline
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure environment
```bash
cp ./env.example .env
# Edit .env if using PostgreSQL; SQLite works out of the box
```

### 4. Create the database tables
```bash
# SQLite (default)
sqlite3 taxi.db < sql/create_tables.sql

# PostgreSQL
psql -U your_user -d taxi_db -f sql/create_tables.sql
```

### 5. Run the pipeline once
```bash
python pipeline.py
```

### 6. Run with a local CSV (skip download)
```bash
python pipeline.py --file data/raw/my_trips.csv
```

### 7. Start the daily scheduler
```bash
python scheduler.py
```

---

## 📊 Sample Output

```
====================================================
CSV Pipeline started at 2024-01-15 00:00:01 UTC
====================================================

[1/4] Extracting CSV data...
  Downloading: NYC Yellow Taxi Trip Data
  Saved to data/raw/nyc_taxi_trips_20240115_000001.csv (45.2 MB)

[2/4] Transforming data...
  Reading CSV: data/raw/nyc_taxi_trips_20240115_000001.csv
    Chunk 1: 100000 rows in → 97312 rows out
    Chunk 2: 100000 rows in → 96874 rows out
    Chunk 3: 52000 rows in → 50421 rows out
  Total rows after cleaning: 244607

[3/4] Running quality checks...
  Quality checks passed. 244,607 rows ready to load.

[4/4] Loading data into database...
  Loading 244,607 rows into 'taxi_trips' in batches of 10,000...
    Batch 1: 10,000/244,607 rows loaded
    ...
    Batch 25: 244,607/244,607 rows loaded
  Done. 244,607 rows inserted.

====================================================
Pipeline finished in 38.4s
  Files processed : 1
  Rows cleaned    : 244,607
  Rows inserted   : 244,607
====================================================
```

---

## 🔍 Key Design Decisions

**Chunked reading** — Large CSV files are read in 100,000-row chunks using `pd.read_csv(chunksize=...)`. This keeps memory usage flat regardless of file size, which is essential in real data engineering environments.

**Outlier filtering in transform** — Rows with negative fares, zero-distance trips, or implausible passenger counts are dropped during cleaning, not during load. This keeps the load layer simple and fast.

**Audit table** — Every pipeline run logs to a `pipeline_runs` table with rows processed, rows inserted, and timestamp. This is a production best practice that makes debugging and monitoring straightforward.

**`--file` flag** — Allows running the pipeline against a local CSV without re-downloading, which is useful for testing and development.

---

## 🔎 Analytical Queries

After loading, you can explore the data directly in SQL:

```sql
-- Total trips and average fare by vendor
SELECT vendor_id,
       COUNT(*)                       AS total_trips,
       ROUND(AVG(fare_usd), 2)        AS avg_fare,
       ROUND(AVG(trip_distance_miles), 2) AS avg_distance
FROM taxi_trips
GROUP BY vendor_id;

-- Busiest pickup hours
SELECT strftime('%H', pickup_at) AS hour,
       COUNT(*) AS trips
FROM taxi_trips
GROUP BY hour
ORDER BY trips DESC
LIMIT 5;

-- Average tip percentage
SELECT ROUND(AVG(tip_usd / fare_usd * 100), 2) AS avg_tip_pct
FROM taxi_trips
WHERE fare_usd > 0;
```

---

## 📈 Possible Improvements

- [ ] Add retry logic for failed downloads
- [ ] Support multiple CSV sources (COVID data, weather, etc.)
- [ ] Add dbt for SQL-based transformations on top of the raw table
- [ ] Connect Metabase or Grafana for dashboards
- [ ] Migrate orchestration to Apache Airflow
- [ ] Deploy to cloud (AWS S3 → RDS or Google Cloud Storage → BigQuery)
- [ ] Add row-level deduplication using a hash of key columns

---

## 📚 What I Learned

- How to handle **large files in chunks** to avoid memory issues with pandas
- Designing a **two-table schema** with a fact table and an audit/logging table
- The importance of separating **transform logic from load logic** for testability
- Writing **flexible pipelines** that work with both downloaded and local files
- **Batch insertion** strategies for loading large DataFrames efficiently

---

## 📄 License

MIT License — feel free to use this as a starting point for your own projects.

---

*Built by [An] · [LinkedIn](https://www.linkedin.com/in/an-nguyen-3168751a6) · [GitHub](https://github.com/hoangan-bonieeror)*
