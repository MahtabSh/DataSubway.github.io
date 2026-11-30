---
title: "What Happens in One MetroPulse Run?"
date: 2026-11-30
description: "Follow a single Azure Data Factory run from public transit and weather downloads to an extracted GTFS timetable in Azure Data Lake Storage."
categories: ["Azure", "Data Engineering"]
tags: ["Azure Data Factory", "ADLS Gen2", "GTFS", "Orchestration"]
series: ["Azure Learning"]
draft: false
---

MetroPulse Berlin starts with two public sources: the VBB timetable ZIP and an Open-Meteo forecast for Berlin. I wanted to keep both original downloads and make the timetable easy to analyze. That gave my Azure Data Factory workflow a practical requirement: when several runs exist for the same day, the extraction step needs to know which ZIP belongs to the current run.

## One configuration file drives both downloads

I put each source URL, destination prefix, and filename in a small CSV. ADF reads the CSV with a **Lookup** activity. A **ForEach** then passes each row to the same child pipeline. That child uses **Copy data** to land `gtfs.zip` and `weather.json` in the `raw` container under their respective prefixes.

## One run ID keeps ingestion and extraction in sync

The parent pipeline, `pl_metropulse_daily`, passes an `ingestion_date` and its own run ID to both child pipelines. It waits for ingestion to succeed before starting ZIP extraction. The run ID matters because several manual runs can share an ingestion date. Each gets its own folder, and the extraction step reads from that exact folder.

```text
pl_metropulse_daily
  Ingest sources into raw/
    vbb/gtfs-static/ingestion_date=.../run_id=.../gtfs.zip
    open-meteo/weather/ingestion_date=.../run_id=.../weather.json
  After ingestion succeeds, extract the timetable into staging/
    vbb/gtfs-static/ingestion_date=.../run_id=.../
```

I configured the extraction source as **Binary** with **ZipDeflate**. The sink writes the individual GTFS files to `staging`, while the original ZIP stays in `raw`. This lets me inspect the input that produced a particular batch of extracted files.

## What the timetable can answer

I used a local Python notebook to ask how many departures were scheduled per hour at Berlin Hauptbahnhof. It selects stops and platforms under the station, filters trips using the service calendar and its date-specific exceptions, and counts timed departures where boarding is permitted. It also keeps GTFS times such as `25:00:00` with the Saturday service day, even though the clock has passed midnight.

![Scheduled departures by hour at Berlin Hauptbahnhof, with after-midnight departures highlighted in orange](/projects/metropulse-berlin/scheduled-departures.png)

For the 28 November 2026 service day, the notebook counted **2,096 scheduled departures**. The weather forecast stays in raw storage. The chart uses the timetable alone.

Explore the [MetroPulse case study](/projects/metropulse-berlin/) or see the [ADF definitions, configuration, and notebook on GitHub](https://github.com/MahtabSh/metropulse-berlin-adf).
