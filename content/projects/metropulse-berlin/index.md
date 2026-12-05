---
title: "MetroPulse Berlin"
description: "A scheduled Azure Data Factory pipeline and serverless Databricks job that turn Berlin’s public transit timetable into hourly departure counts."
date: 2026-11-30
---

MetroPulse Berlin answers a simple question about Berlin Hauptbahnhof. How many departures are scheduled each hour? I built a scheduled Azure Data Factory pipeline to ingest and validate the timetable, then used a serverless Azure Databricks job to turn each batch into hourly counts in a Delta table.

[View the MetroPulse Berlin repository](https://github.com/MahtabSh/metropulse-berlin-adf)

## From public feeds to staged files

![Scheduled MetroPulse pipeline from the VBB and Open-Meteo feeds through ADF ingestion, extraction, and stop validation to a serverless Databricks job and Delta Lake](architecture.svg)

VBB publishes the timetable as a ZIP archive. Open-Meteo provides the forecast as JSON. I stored the endpoints and destination paths in a CSV configuration file, then used ADF Lookup and ForEach activities to pass each source to the same ingestion pipeline.

The parent pipeline passes the ingestion date and run ID to both ingestion and extraction. Extraction starts after ingestion succeeds and reads the archive from that specific run. It writes the individual timetable files to `staging` and keeps the source ZIP in `raw`.

After extraction succeeds, an ADF Mapping Data Flow checks the staged `stops.txt`. It writes records with a populated stop ID to an accepted CSV and sends records with a missing or blank ID to quarantine with a rejection reason.

![An earlier parent pipeline run showing successful ingestion, extraction, and stop validation](adf-milestone-4-pipeline.png)

[See the five pipelines and the validation flow](/posts/what-happens-in-one-metropulse-run/#what-if-a-stop-id-is-missing).

## From a scheduled run to a Delta table

The schedule stamps the batch with Berlin’s calendar date. Once validation succeeds, ADF passes the same staged batch, the timetable service date, and the station ID to Databricks. A PySpark notebook reads the files through a Unity Catalog volume and writes one row per station, service date, and service hour to `hourly_departures`.

![ADF run with green success checks for source ingestion, VBB extraction, stop validation, and the hourly departures Databricks job](adf-successful-daily-run.png)

*The completed parent pipeline run, including the Databricks job.*

The first attempt to run the notebook from ADF hit VM quota and capacity errors. I moved it to a saved serverless job and called it with ADF’s **Databricks Job** activity. I also recovered from an upstream ADF debug cluster error by restarting the Data Flow debug session. [See the errors and fixes](/posts/what-happens-in-one-metropulse-run/#what-broke-and-how-i-fixed-it).

## A Saturday at Berlin Hauptbahnhof

![A bar chart of scheduled boarding departures by hour, with the busiest hours around late morning through evening](scheduled-departures.png)

The original local Python notebook counted **2,096 scheduled boarding departures** for the 28 November 2026 service day. It applied calendar exceptions, selected child stops and platforms under Berlin Hauptbahnhof, and kept after-midnight departures with the Saturday service day where the timetable specifies them. The chart shows planned service. The weather data remains available in raw storage for separate analysis.

## Failure, recovery, and alerting

I completed a recovery drill that isolated each run’s outputs, triggered a missing-file failure, and reran validation after uploading the fixture. The drill also tested Azure Monitor email notifications for pipeline failures. [See the recovery test steps](https://github.com/MahtabSh/metropulse-berlin-adf/blob/main/docs/milestone-5-recovery-runbook.md).

Data sources: [VBB GTFS datasets](https://unternehmen.vbb.de/digitale-services/datensaetze/) and [Open-Meteo forecast API](https://open-meteo.com/en/docs).
