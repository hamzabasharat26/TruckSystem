# Intelligent Truck Turnaround System

Django application that monitors truck turnaround at loading docks, with role-based dashboards, safety events, alerts and downloadable reports. Detection results are ingested from JSON files, so an external computer vision process can feed the dashboards.

> This variant includes production settings, a Procfile and a deployment workflow.

## Features

- Operations, supervisor, executive, safety and analytics dashboards
- Data model for trucks, truck events, docks, equipment, safety events, performance metrics and alerts
- JSON detection ingestion (`core/detection_handler.py`)
- JSON APIs for live events, alerts, detections, site map and dashboard statistics
- Shift and analytics report downloads
- Management commands that generate sample data

## Stack

Django 4.2, Django Channels, Plotly, pandas, ReportLab. See `requirements.txt`.

## Run locally

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py setup_sample_data
python manage.py runserver
```

Sample accounts and settings in this repository are for local development only. Replace credentials and secret keys before any deployment.

## Related repositories

`Inteligent-Truck`, `TruckSystem` and `TruckTurnAroundSystem` are variants of the same application with different deployment setups.
