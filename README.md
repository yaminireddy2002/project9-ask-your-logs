# Project 9 – Ask Your Logs

**Student:** Yamini  
**Instructor:** Dr. Michael Litman  

## Project Overview

This project demonstrates the deployment and validation of an observability environment using Docker Compose, Prometheus, Grafana, OpenSearch, and OpenSearch Dashboards. The project includes centralized log analysis, monitoring dashboards, manual incident investigation, and evaluation of AI-assisted log analysis.

## Files Included

- REPORT.docx – Complete project report with screenshots and analysis.
- keeping-watch.txt – AI verification report comparing manual investigation with AI-assisted analysis.
- agent-log.txt – Record of project tasks and verification activities.
- ask_logs.py – AI-assisted natural-language log analysis script.
- docker-compose.observability.yml – Docker Compose configuration for the observability stack.
- prometheus.yml – Prometheus configuration file.
- sample-logs.jsonl – Sample application log dataset.

## Project Tasks Completed

- Deployed the observability stack using Docker Compose.
- Verified Docker, Grafana, Prometheus, OpenSearch, and OpenSearch Dashboards.
- Imported 14 log records into OpenSearch.
- Investigated the checkout failure using manual OpenSearch queries.
- Identified the payment service timeout (HTTP 504) as the root cause.
- Correlated events using trace identifiers.
- Configured Grafana and verified monitoring with the PromQL `up` query.
- Evaluated AI-assisted log analysis using `ask_logs.py`.

## AI Investigation

The provided `ask_logs.py` script executed successfully after the required Python dependencies were installed. However, the script required an OpenAI-compatible endpoint or valid API credentials to generate AI filters. Since these credentials were unavailable in the lab environment, AI-generated filters could not be produced. Manual OpenSearch investigation was therefore used to verify the incident findings.

## Outcome

The observability environment functioned successfully, allowing manual investigation to identify the payment service timeout as the root cause of the checkout failure. The project demonstrates the importance of combining centralized logging, monitoring, and human verification when investigating production incidents.