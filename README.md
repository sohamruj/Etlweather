# ETL Weather

An Apache Airflow project that extracts current weather data from the Open-Meteo API, transforms it, and loads it into PostgreSQL.

## Overview

The `weather_etl_pipeline` DAG runs daily and processes weather data for Kolkata:

- Latitude: `22.572645`
- Longitude: `88.363892`

The pipeline uses the TaskFlow API and has three tasks:

1. `extract_weather_data`: Calls the Open-Meteo forecast API.
2. `transform_weather_data`: Selects the fields needed for storage.
3. `load_weather_data`: Creates the `weather_data` table when necessary and inserts the transformed record.

## Weather data

Open-Meteo returns the current weather fields. The pipeline stores:

| Column | Source |
|---|---|
| `latitude` | `LATITUDE` in the DAG |
| `longitude` | `LONGITUDE` in the DAG |
| `temperature` | `current_weather.temperature` |
| `windspeed` | `current_weather.windspeed` |
| `winddirection` | `current_weather.winddirection` |
| `weathercode` | `current_weather.weathercode` |
| `timestamp` | PostgreSQL `CURRENT_TIMESTAMP` |

Open-Meteo does not require an API key for the endpoint used by this project.

## Project structure

```text
dags/
  etlweather.py          Weather extraction, transformation, and loading DAG
tests/
  dags/                  DAG validation tests
Dockerfile               Astro Runtime image
requirements.txt         Airflow provider dependencies
airflow_settings.yaml    Local HTTP connection configuration
```

## Requirements

- Docker Desktop
- Astronomer Astro CLI
- Internet access for the Open-Meteo API

The project requires these Airflow providers:

- `apache-airflow-providers-http`
- `apache-airflow-providers-postgres`

## Local setup

1. Start Docker Desktop.

2. Start the Astro project:

   ```powershell
   astro dev start
   ```

3. Open Airflow at:

   ```text
   http://localhost:8080
   ```

4. Enable `weather_etl_pipeline` in the Airflow UI and trigger it manually if needed.

The Astro CLI builds the Docker environment and adds the `open_meteo_api` connection from `airflow_settings.yaml`.

## Airflow connections

### Open-Meteo HTTP connection

The local configuration in `airflow_settings.yaml` defines:

```yaml
conn_id: open_meteo_api
conn_type: http
conn_host: api.open-meteo.com
```

The DAG requests:

```text
/v1/forecast?latitude=22.572645&longitude=88.363892&current_weather=true
```

### PostgreSQL connection

The DAG uses the Airflow connection ID `postgres_default`. A default PostgreSQL connection may already be available in the Astro environment. If the connection is missing or differs from the local database, create or update it in the Airflow UI under **Admin > Connections**.

The target table is:

```sql
CREATE TABLE IF NOT EXISTS weather_data (
    latitude FLOAT,
    longitude FLOAT,
    temperature FLOAT,
    windspeed FLOAT,
    winddirection FLOAT,
    weathercode INT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Run commands

Start the environment:

```powershell
astro dev start
```

Restart after dependency or configuration changes:

```powershell
astro dev restart
```

Stop the environment:

```powershell
astro dev stop
```

Run DAG validation tests:

```powershell
astro dev pytest tests/dags/test_dag_example.py
```

## Query stored data

With the PostgreSQL connection available, query the loaded records:

```sql
SELECT *
FROM weather_data
ORDER BY timestamp DESC;
```

## Change the location

Update these values in `dags/etlweather.py`:

```python
LATITUDE = '22.572645'
LONGITUDE = '88.363892'
```
