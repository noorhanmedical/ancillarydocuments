# Plexus Ancillary Documents

Order notes and procedure notes for ancillary testing (BrainWave, VitalWave, Ultrasound), built per encounter from the facility billing sheets in Google Drive.

This repository holds a copy of the page that runs as a Claude artifact. The live page is the artifact; this copy is for safekeeping and reference.

## What is here

| File | What it is |
|---|---|
| `index.html` | The whole page: markup, styles and script in one file |

## How it runs

- It is published as a Claude artifact and uses the artifact runtime for Google Drive access, saved data, downloads and note writing. Opened as a plain file in a browser, it will not load any data.
- Patient data is not in this file. It is read from Google Drive when the page is opened by someone who has access to those sheets.
- Saved notes, hand-added patients and facility settings live in the artifact's own database, not in this repository.
- Submitted notes are written as PDFs to the UNSIGNED folders under PATIENT NOTES in Google Drive. The page does nothing else in Drive.

## Snapshot

Copied from artifact version `1796852318-261f` on 2026-12-09.
