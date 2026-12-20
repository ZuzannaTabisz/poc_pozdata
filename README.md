# POZ.DATA — Proof of Concept

*[English version below](#pozdata--proof-of-concept-en)*

Prototyp (PoC) miejskiej platformy danych i **Data Governance** dla Poznania. Projekt demonstruje, jak łączyć rozproszone, „brudne” źródła danych (na przykładzie symulowanych zbiorów ZTM i MPU), automatycznie je czyścić, testować ich jakość, generować Katalog Danych z grafem powiązań (*Data Lineage*) oraz wizualizować dane przestrzenne w przeglądarce.

## Główne elementy projektu

- **Generatory syntetycznych danych:**
  - `generate_data.py` — tworzy rozproszone zbiory z celowo wprowadzonymi błędami jakości (`ztm_stary_system.csv` z błędami czujników, wartościami ujemnymi i niespójną wielkością liter oraz `mpu_nowy_system.json` z brakami współrzędnych GPS).
  - `genertate_shape.py` — generuje poligony stref planowania przestrzennego (`poznan_strefy.geojson`) oraz zbiór czasowy ZTM ze wstrzykniętymi anomaliami (`ztm_czasowe.csv`).
- **Pulpit analityczny i eksplorator (`dashboard.py`):**
  - **Mapa przestrzenna (PyDeck)** — wizualizacja poligonów dzielnic/stref Poznania z pliku GeoJSON.
  - **Wyszukiwarka zbiorów (Data Explorer)** — skanowanie plików w locie z użyciem DuckDB, wyznaczanie zakresu czasowego, automatyczny raport jakości danych (alerty dla wartości `NULL` i ujemnych) oraz podgląd rekordów.
- **Transformacje i Data Governance (`dbt` + `DuckDB`):**
  - `models/stg_ztm.sql` — czyszczenie i standaryzacja danych z `ztm_stary_system.csv`.
  - `models/schema.yml` — dokumentacja modelu i automatyczne testy jakości (`not_null`).
  - **Katalog Danych i Data Lineage** — generowany i serwowany przez `dbt docs`.
- **Opcjonalny stack BI w Dockerze (`docker-compose.yaml`):**
  - PostgreSQL 15 (`poz_data_postgres`) oraz Metabase (`poz_data_metabase` na porcie `3000`).

## Wymagania

- Python 3.10+ (zalecane środowisko wirtualne `venv`)
- Pakiety Python:
  - `duckdb` — lokalny silnik analityczny
  - `pandas` — przetwarzanie danych
  - `streamlit` — aplikacja webowa i dashboard
  - `pydeck` — interaktywne mapy przestrzenne 3D
  - `dbt-duckdb` — transformacje, testy jakości i katalog danych
- Opcjonalnie: Docker + Docker Compose (dla PostgreSQL i Metabase)

## Uruchomienie lokalne

### 1. Instalacja zależności

```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install duckdb pandas streamlit pydeck dbt-duckdb
```

### 2. Wygenerowanie danych źródłowych

```bash
# Dane surowe do warstwy dbt (ztm_stary_system.csv, mpu_nowy_system.json)
python generate_data.py

# Dane przestrzenne i czasowe dla dashboardu (poznan_strefy.geojson, ztm_czasowe.csv)
python genertate_shape.py
```

### 3. Uruchomienie dashboardu (Streamlit)

```bash
streamlit run dashboard.py
```

### 4. Pipeline dbt, testy jakości i Katalog Danych

```bash
# 1. Transformacja i czyszczenie danych
dbt run --profiles-dir .

# 2. Audyt jakości danych (testy z models/schema.yml)
dbt test --profiles-dir .

# 3. Wygenerowanie Katalogu Danych i grafu powiązań (Data Lineage)
dbt docs generate --profiles-dir .

# 4. Uruchomienie Katalogu Danych w przeglądarce (http://localhost:8080)
dbt docs serve --profiles-dir .
```

### 5. Opcjonalnie: PostgreSQL + Metabase (Docker)

```bash
docker compose up -d
```

Metabase będzie dostępny pod adresem `http://localhost:3000`, a baza PostgreSQL na porcie `5432`.

---

<a id="pozdata--proof-of-concept-en"></a>

# POZ.DATA — Proof of Concept

A Proof of Concept (PoC) for a municipal data platform and **Data Governance** setup for the city of Poznań. The project demonstrates how to ingest siloed, "dirty" datasets (simulated ZTM transit and MPU urban planning sources), clean and test them automatically, generate a Data Catalog with **Data Lineage**, and visualize geospatial data in the browser.

## Key Components

- **Synthetic data generators:**
  - `generate_data.py` — creates siloed datasets with intentional quality issues (`ztm_stary_system.csv` with sensor errors, negative values, and inconsistent casing; `mpu_nowy_system.json` with missing GPS coordinates).
  - `genertate_shape.py` — generates urban planning zone polygons (`poznan_strefy.geojson`) and a time-series ZTM dataset with injected anomalies (`ztm_czasowe.csv`).
- **Analytics Dashboard & Data Explorer (`dashboard.py`):**
  - **Geospatial Map (PyDeck)** — renders Poznań district/zone polygons from GeoJSON.
  - **Data Explorer** — scans datasets on the fly using DuckDB, extracts time ranges, runs automated data quality checks (warnings for `NULL` and negative values), and previews raw records.
- **Transformations & Data Governance (`dbt` + `DuckDB`):**
  - `models/stg_ztm.sql` — cleans and standardizes `ztm_stary_system.csv`.
  - `models/schema.yml` — model documentation and automated quality tests (`not_null`).
  - **Data Catalog & Data Lineage** — generated and served via `dbt docs`.
- **Optional Docker BI stack (`docker-compose.yaml`):**
  - PostgreSQL 15 (`poz_data_postgres`) and Metabase (`poz_data_metabase` on port `3000`).

## Requirements

- Python 3.10+ (a virtual environment is recommended)
- Python packages:
  - `duckdb` — local analytical engine
  - `pandas` — data manipulation
  - `streamlit` — web app & dashboard
  - `pydeck` — interactive 3D geospatial maps
  - `dbt-duckdb` — transformations, data quality tests, and data catalog
- Optional: Docker + Docker Compose (for PostgreSQL and Metabase)

## Running Locally

### 1. Install dependencies

```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install duckdb pandas streamlit pydeck dbt-duckdb
```

### 2. Generate sample datasets

```bash
# Raw siloed data for dbt (ztm_stary_system.csv, mpu_nowy_system.json)
python generate_data.py

# Geospatial polygons and time-series data for the dashboard (poznan_strefy.geojson, ztm_czasowe.csv)
python genertate_shape.py
```

### 3. Launch the dashboard (Streamlit)

```bash
streamlit run dashboard.py
```

### 4. Run dbt pipeline, quality tests, and Data Catalog

```bash
# 1. Transform and clean the data
dbt run --profiles-dir .

# 2. Run data quality audit (tests defined in models/schema.yml)
dbt test --profiles-dir .

# 3. Generate the Data Catalog and Data Lineage graph
dbt docs generate --profiles-dir .

# 4. Serve the Data Catalog in the browser (http://localhost:8080)
dbt docs serve --profiles-dir .
```

### 5. Optional: PostgreSQL + Metabase (Docker)

```bash
docker compose up -d
```

Metabase will be available at `http://localhost:3000` and PostgreSQL on port `5432`.
