CleanAir Platform

CleanAir is an intelligent, serverless multi-agent routing and municipal intervention ecosystem designed to protect commuters from urban pollution hotspots.

Overview

The platform fuses real-time BigQuery spatial analytics, satellite imagery, and citizen uploads with Gemini 2.5 Flash to map hyper-local neighborhood hotspots and dispatch municipal resources where needed.

Architecture

Backend: FastAPI (Python 3.11)

Frontend: Flutter Web (compiled and served statically)

Data Lake: Google BigQuery (Geospatial GIS layers)

AI Engine: Vertex AI (Gemini 2.5 Flash)

Infrastructure: Google Cloud Run (Serverless, scale-to-zero)

Key Features

Spatial Hotspot Isolation: Uses BigQuery GIS to identify local AQI anomalies in sub-350ms.

Multi-Agent Orchestrator: Concurrent asynchronous agents handle spatial mapping and environmental monitoring.

Eco-Advisor: Uses Gemini 2.5 Flash to provide conversational, empathetic route safety advice.

Unified Deployment: Single-container serverless architecture for zero-cold-start performance.

Getting Started

API Setup: Ensure your GEMINI_API_KEY is set in the environment variables.

Database: Verify GOOGLE_APPLICATION_CREDENTIALS points to your service account key.

Deployment: Use the deploy.sh script to build the Flutter web assets and deploy the backend container to Google Cloud Run.

API Endpoints

GET /api/health - System health check.

GET /api/v1/hotspots - Retrieves current active pollution hotspots.

POST /api/v1/eco-route - Calculates multi-agent eco-route recommendations.


## Gen AI & AI Services Utilized

CleanAir combines generative AI, multi-agent orchestration, and predictive modeling on Google Cloud to turn raw street-level signals into verified hazards, forecasts, and municipal actions:

* **Google Cloud Agent Development Kit (ADK)**
  * **Where it is used:** In the multi-agent triage and orchestration layer between data ingestion and BigQuery storage.
  * **How it helps:** Coordinates specialized agents that evaluate incoming citizen reports and environmental signals, cluster related incidents, and surface high-priority hazards instead of passing unfiltered noise downstream.
* **Gemini (Multimodal & Generative AI)**
  * **Where it is used:** Inside the ADK multi-agent pipeline (including visual hazard inspection) and the insights/reporting layer.
  * **How it helps:** Analyzes citizen-submitted photos of smoke, dust, or plumes to separate harmless sources (such as steam) from dangerous events (such as dump or e-waste fires), while producing natural-language summaries, Q&A responses, and alert context.
* **Vertex AI**
  * **Where it is used:** In the predictive analytics and hotspot detection stage.
  * **How it helps:** Runs time-series forecasting and anomaly/hotspot analysis over traffic, weather, and sensor telemetry to project 24-hour AQI shifts and warn of emerging smog traps and commute-time spikes ahead of time[cite: 6, 8, 9, 10, 11].


