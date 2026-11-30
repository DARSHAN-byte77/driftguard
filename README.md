# 🌊 DriftGuard — Coastal Marine Debris Detection & 48-Hour Drift Forecasting

**DriftGuard** is an AI-powered coastal intelligence and marine debris response platform built for the **Malpe, Kaup, and Udyavara** coastal sectors in Karnataka. It combines citizen/field geotagged image reporting, browser-side object detection, Sentinel-2 satellite spectral patch analysis, and 48-hour ocean drift trajectory forecasting to help coastal patrol and cleanup teams locate and intercept floating debris faster.

---

## ✨ Key Features

- **Geotagged Debris Reporting:** Upload coastal or offshore photos with EXIF GPS extraction and real-time classification (`TensorFlow.js` + `COCO-SSD`).
- **48-Hour Drift Cone Forecasting:** Interactive Leaflet map (`Esri World Dark Gray` & satellite layers) projecting likely 24h–48h debris dispersion trajectories across Malpe, Kaup, and Udyavara sectors.
- **Sentinel-2 & MARIDA Integration:** FastAPI backend pipeline designed to ingest Sentinel-2 multispectral data via Google Earth Engine (GEE) and MARIDA marine debris patches.
- **Cleanup & Organisation Portal:** Role-based response dashboard for coastal authorities and volunteer cleanup crews to claim, track, and resolve reported debris clusters.
- **Offline-Resilient Frontend:** Automatic `localStorage` fallback mode ensures uninterrupted field logging even under low coastal connectivity.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, Leaflet, TensorFlow.js (`COCO-SSD`), `exifr` |
| **Backend** | Python, FastAPI, SQLAlchemy, Pydantic, Uvicorn |
| **Geospatial & AI** | Google Earth Engine (`earthengine-api`), Sentinel-2 / MARIDA, GeoJSON |
| **Deployment** | Netlify (Frontend), GitHub (`DARSHAN-byte77/driftguard`) |

---

## 📂 Project Structure

```text
driftguard/
├── client/          # React + Vite frontend (DriftMap, Reporting, Organisation Portal)
└── backend/         # FastAPI server, database models, GEE & MARIDA pipelines
