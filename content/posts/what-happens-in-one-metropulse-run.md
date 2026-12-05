---
title: "What Happens in One MetroPulse Run?"
date: 2026-11-30
description: "Follow a scheduled MetroPulse run from public transit and weather feeds to a Delta table of hourly departures, including the Azure errors I fixed along the way."
categories: ["Azure", "Data Engineering"]
tags: ["Azure Data Factory", "Azure Databricks", "ADLS Gen2", "GTFS", "Orchestration"]
series: ["Azure Learning"]
draft: false
---

**MetroPulse Berlin counts scheduled departures at Berlin Hauptbahnhof.** Azure Data Factory downloads the public VBB timetable and an Open-Meteo forecast, preserves both original files, and validates the extracted stop records. Azure Databricks then calculates hourly departure counts and writes them to a Delta table.

## Project architecture

![MetroPulse architecture from the ADF schedule through source ingestion, timetable extraction, and stop validation to the Databricks job and Delta table.](/projects/metropulse-berlin/architecture.svg)

The `raw` container holds the VBB timetable ZIP and Open-Meteo forecast JSON. The `staging` container holds the extracted timetable files. Databricks reads the staged files through a Unity Catalog volume.

## The five ADF pipelines

| Pipeline | What it does |
| --- | --- |
| `pl_metropulse_daily` | Runs ingestion, extraction, and stop validation in order, then starts the Databricks job. |
| `pl_ingest_sources` | Reads the source list with **Lookup** and calls the download pipeline once per source with **ForEach**. |
| `pl_ingest_http_to_raw` | Downloads one file with **Copy data** and saves it to `raw`. |
| `pl_prepare_vbb_static` | Reads the VBB ZIP from `raw` and extracts its files to `staging`. |
| `pl_validate_vbb_stops` | Checks the extracted `stops.txt` and writes accepted and quarantined rows separately. |

![ADF Studio canvas showing the parent pipeline's two Execute Pipeline activities connected by a green success arrow](/projects/metropulse-berlin/adf-parent-pipeline.png)

*The original ingestion and extraction pipeline. The version that adds stop validation is shown below.*

## One configuration file drives both downloads

I put each source URL, destination prefix, and filename in a small CSV. ADF reads the CSV with a **Lookup** activity. A **ForEach** then passes each row to the same child pipeline. That child uses **Copy data** to land `gtfs.zip` and `weather.json` in the `raw` container under their respective prefixes.

![ADF Studio canvas showing Lookup_Sources connected to ForEach_Source, with an Execute Pipeline activity inside the loop](/projects/metropulse-berlin/adf-source-ingestion.png)

*Source ingestion in ADF Studio. The loop calls the same download pipeline for each row in the configuration file.*

## One run ID keeps ingestion and extraction in sync

The parent pipeline, `pl_metropulse_daily`, passes an `ingestion_date` and its own run ID to both child pipelines. It waits for ingestion to succeed before starting ZIP extraction. The run ID matters because several manual runs can share an ingestion date. Each gets its own folder, and the extraction step reads from that exact folder.

I configured the extraction source as **Binary** with **ZipDeflate**. The sink writes the individual GTFS files to `staging`, while the original ZIP stays in `raw`. This lets me inspect the input that produced a particular batch of extracted files.

## A successful ingestion and extraction run

On 30 November 2026, ADF Monitor recorded both parent activities as **Succeeded**. These durations are from that run.

| Activity | Status | Duration |
| --- | --- | ---: |
| `Run_Source_Ingestion` | Succeeded | 53 s |
| `Run_VBB_Extraction` | Succeeded | 27 s |

## What if a stop ID is missing?

A stop ID is how GTFS links a station or platform to its scheduled trips. Once extraction succeeds, the parent pipeline passes that run’s staged folder to `pl_validate_vbb_stops`. The validation reads `stops.txt` from that folder.

![ADF parent pipeline showing successful ingestion, extraction, and stop validation](/projects/metropulse-berlin/adf-milestone-4-pipeline.png)

The Mapping Data Flow splits the rows into two streams. If `stop_id` is null, empty, or whitespace-only, the row goes to a quarantine CSV with a rejection reason. The remaining rows go to the accepted CSV. Keeping them separate makes it possible to review the rejected records while still retaining the original timetable.

![ADF Mapping Data Flow showing accepted stop rows and rejected rows enriched with a reason before quarantine](/projects/metropulse-berlin/adf-milestone-4-data-flow.png)

The three green status checks show that ingestion, extraction, and validation completed in the captured run. The earlier durations apply to the two-step run above.

## How the schedule and Databricks job fit together

The ADF Schedule trigger converts its scheduled time to Berlin’s calendar date and passes it as `ingestion_date`. Together with the parent run ID, that date identifies the batch in storage. The separate `service_date` parameter selects the day to analyze in the timetable.

After stop validation succeeds, ADF calls a saved Databricks job with three inputs. `stops_folder` is the Unity Catalog volume path to the exact batch, `service_date` selects the timetable day, and `station_id` identifies Berlin Hauptbahnhof. The PySpark notebook applies the GTFS calendar and date exceptions, counts departures where boarding is permitted, and writes the result to `hourly_departures`. Hours after midnight can still belong to the same GTFS service day.

![Successful ADF run showing source ingestion, VBB extraction, stop validation, and Build_Hourly_Departures](/projects/metropulse-berlin/adf-successful-daily-run.png)

*All four activities succeeded in the captured run.*

## What broke and how I fixed it

| What I saw | What worked |
| --- | --- |
| The ADF Notebook activity rejected `Standard_D4_v5`. Other classic VM sizes either hit my Azure for Students quota or were unavailable in Germany West Central. | I created a saved Databricks job with a serverless Notebook task and called it through ADF’s **Databricks Job** activity. |
| The ADF job picker kept loading, and the Databricks workspace showed an empty jobs list. | I saved and ran the job in Databricks first, then selected it in ADF. |
| The notebook received an empty folder parameter, and the example Delta target schema was missing. | I passed the current staged batch path explicitly and used an existing Unity Catalog schema for the table. |
| The upstream stop validation returned “Spark cluster not found” during ADF debugging. | I restarted the ADF Data Flow debug session and reran the pipeline. |

[See the exact errors and job parameters in the GitHub README](https://github.com/MahtabSh/metropulse-berlin-adf#troubleshooting-the-azure-run).

## What the timetable can answer

I used a local Python notebook to ask how many departures were scheduled per hour at Berlin Hauptbahnhof. It selects stops and platforms under the station, filters trips using the service calendar and its date-specific exceptions, and counts timed departures where boarding is permitted. It also keeps GTFS times such as `25:00:00` with the Saturday service day, even though the clock has passed midnight.

![Scheduled departures by hour at Berlin Hauptbahnhof, with after-midnight departures highlighted in orange](/projects/metropulse-berlin/scheduled-departures.png)

For the 28 November 2026 service day, the local notebook counted **2,096 scheduled departures**. The weather forecast stays in raw storage. The chart uses the timetable alone.

## Failure, recovery, and alerting

I completed the recovery drill in Azure. I gave each validation attempt separate output folders, ran the validator with a deliberately missing file, then uploaded the fixture and reran validation with the same input folder. I used a separate failed run to test Azure Monitor email delivery. [Read the recovery runbook](https://github.com/MahtabSh/metropulse-berlin-adf/blob/main/docs/milestone-5-recovery-runbook.md).

Explore the [MetroPulse case study](/projects/metropulse-berlin/) or see the [ADF definitions, configuration, and notebook on GitHub](https://github.com/MahtabSh/metropulse-berlin-adf).
