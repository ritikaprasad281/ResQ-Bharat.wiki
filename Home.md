# ResQ Bharat â€” Documentation

**Live app:** https://resqbharat.web.app

ResQ Bharat is an AI-powered, satellite-grounded flood intelligence platform for
river basins across India. It fuses satellite radar, terrain, built-up surface,
cropland, population and live weather into flood-prone zone maps, a transparent
live flood-risk score, rainfall forecasts, floodplain-development monitoring,
agricultural crop-loss estimates, and a multilingual Gemini assistant â€” covering
**100 study areas across 28 states + 8 union territories**.

This documentation set is split into a **technical wiki** (for engineers,
reviewers and maintainers) and a **user guide** (for responders, officials and
residents using the app).

> **Scope note.** This documentation describes the system as implemented in this
> repository. Where a capability is cached, modelled, simulated, partially
> implemented, or planned, it is labelled as such. Risk scores are a transparent
> early-warning index, **not** a calibrated probability or an official forecast.

---

## Technical documentation

| Page | What it covers |
|---|---|
| [Architecture overview](Architecture-Overview) | High-level system design and request flow |
| [System components](System-Components) | Frontend, backend, services and clients |
| [Data flow and pipelines](Data-Flow-and-Pipelines) | How a request becomes a rendered answer |
| [Flood-risk methodology](Flood-Risk-Methodology) | The exact risk formula and its inputs |
| [Geospatial and satellite data](Geospatial-and-Satellite-Data) | Earth Engine datasets and derivations |
| [Agriculture crop loss](Agriculture-Crop-Loss) | Crop-loss estimation model and assumptions |
| [Floodplain development](Floodplain-Development) | Multi-signal construction change detection |
| [AI and Gemini integration](AI-and-Gemini-Integration) | Gemini capabilities, grounding and safety |
| [API reference](API-Reference) | Every REST endpoint with request/response notes |
| [Data sources and provenance](Data-Sources-and-Provenance) | Source datasets, freshness and licensing notes |
| [Data models](Data-Models) | Firestore documents and API payload shapes |
| [Deployment and infrastructure](Deployment-and-Infrastructure) | Cloud Run, Hosting, Storage, Pub/Sub |
| [Configuration and environment](Configuration-and-Environment) | Environment variables and settings |
| [Security and privacy](Security-and-Privacy) | Data handling, secrets and threat notes |
| [Performance and reliability](Performance-and-Reliability) | Caching, concurrency and fallbacks |
| [Testing and validation](Testing-and-Validation) | Unit tests and SAR validation methodology |
| [Limitations and roadmap](Limitations-and-Roadmap) | Known gaps and honest caveats |

## User guide

| Page | What it covers |
|---|---|
| [User guide home](User-Guide) | Index and orientation for end users |
| [Getting started](Getting-Started) | First visit and choosing an area |
| [Home dashboard](Home-Dashboard) | Reading the landing page at a glance |
| [Flood intelligence](Flood-Intelligence) | Zones, risk score and damage scenarios |
| [Location and map navigation](Location-and-Map-Navigation) | Finding and moving around areas |
| [Floodplain development](User-Guide-Floodplain-Development) | Reading the construction-change view |
| [Agriculture crop loss](User-Guide-Agriculture-Crop-Loss) | Reading crop-loss estimates |
| [Reports and response](Reports-and-Response) | Filing a citizen hazard report |
| [Gemini AI help](Gemini-AI-Help) | Using the assistant and photo check |
| [Multilingual and voice](Multilingual-and-Voice) | Languages, speech input and read-aloud |
| [Flood safety](Flood-Safety) | Offline preparedness guidance |
| [Methodology and data quality](Methodology-and-Data-Quality) | What the numbers mean (and don't) |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [Frequently asked questions](Frequently-Asked-Questions) | Quick answers |

---

## System at a glance

```mermaid
flowchart TB
    User["Resident / responder / official"]
    FE["React + Vite SPA<br/>(Firebase Hosting)"]
    API["FastAPI backend<br/>(Cloud Run, asia-south1)"]
    EE["Google Earth Engine<br/>satellite + terrain analysis"]
    OM["Open-Meteo<br/>rainfall (live + forecast)"]
    GEM["Gemini<br/>briefings, chat, vision, alerts"]
    FS["Firestore<br/>caches + reports"]
    GCS["Cloud Storage<br/>pre-rendered imagery"]
    PS["Pub/Sub<br/>alert dispatch"]

    User --> FE
    FE -->|REST /api| API
    API --> EE
    API --> OM
    API --> GEM
    API --> FS
    API --> GCS
    API --> PS
```

## Quick links

- Source approach note (original Ganga design): [ganga-flood-approach.md](Ganga-Flood-Approach)
- Project README: [../README.md](Home)
- Backend code: `backend/app/`
- Frontend code: `frontend/src/`

## Emergency reminder

ResQ Bharat is a decision-support and demonstration tool. Its outputs must be
validated before any operational use. In an emergency in India, call **112**.
