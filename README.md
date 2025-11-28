# Event Data Fusion Dashboard

A lightweight data integration platform that ingests multiple public data sources and exposes unified analytics.

## Overview

This system pulls data from multiple public APIs including weather, news, and financial sources. It normalizes schemas, removes duplicates, correlates events by timestamp and location, and stores results in SQLite. The dashboard provides search, filtering, and correlation analysis across the fused datasets.

## Features

- Multi-source data ingestion from public APIs
- ETL pipeline with cleaning and normalization
- SQLite storage for persistent data
- Correlation heatmap visualization
- Search and filter interface by date, location, keyword, severity
- Event timeline and analytics

## Technical Stack

Python, Flask, SQLite, Pandas, Chart.js, HTML/CSS/JavaScript

## Installation
```bash
pip install -r requirements.txt
python ingest.py
python app.py
```

Access the dashboard at http://localhost:5000/dashboard

## Architecture
```
fusion_dashboard/
├── app.py              # Flask routes and APIs
├── ingest.py           # Data ingestion scripts
├── fusion.py           # Merge and correlation logic
├── db.sqlite           # Local database
├── templates/
│   └── dashboard.html
└── static/
    └── charts.js
```

## Data Pipeline

1. Fetch from multiple APIs on schedule
2. Normalize timestamps and schema
3. Deduplicate records
4. Correlate by timestamp and location
5. Store in relational database
6. Expose via REST API and dashboard

## Use Case

Demonstrates data engineering, ETL design, multi-source integration, and analytics dashboard development. This type of data fusion workflow is core to platforms like Palantir Gotham and Foundry.
