![StrapCheck AI Banner](assets/gallery/00_strapcheck_header_banner.jpg)

# StrapCheck AI — Project Wiki

**Tagline:** *Strap Before You Start. Ride Safe. Save Lives.*  
**Author:** Ranjeet Kumar

**StrapCheck AI** is an intelligent road safety platform that uses computer vision, machine learning, and IoT sensors to verify helmet usage and assess chin strap fastening for riders and pillion passengers. It features real-time alerts, smart helmet connectivity, emergency SOS, multilingual voice guidance, and safety analytics to promote safer two-wheeler journeys.

## Quick Navigation

| Wiki Section | Description |
|---|---|
| [System Architecture](System-Architecture) | End-to-end architecture, pre-ride workflow, IoT/SOS sequence & DPDP privacy model |
| [AI Engine & Dataset](AI-Engine-and-Dataset) | Dual-stage YOLO + MobileNetV3 asymmetric-loss classifier, rider-grouped splits & `pip` setup |
| [IoT ESP32 Hardware](IoT-ESP32-Hardware) | ESP32 BLE GATT buckle sensor, FSR tension pad, MPU6050 IMU & passive safety boundary |
| [API & Database Reference](API-and-Database-Reference) | FastAPI endpoints, WebSockets, JWT/RBAC, and 18-table PostgreSQL ER diagram |
| [Charts & Benchmark Data](Charts-and-Benchmark-Data) | Matplotlib pie charts, bar charts, confusion matrix, telemetry plot & CSV/JSON datasets |
| [Visual Gallery](Visual-Gallery) | 22 high-resolution UI/UX, hardware, educational & architecture visual plates |
| [Research Paper](Research-Paper) | IEEE-style paper detailing methodology, FAR minimization & prototype benchmarks |
| [2-Min Demo Video Script](Demo-Video-Script) | 16:9 Full HD storyboard, OBS/CapCut guide & timed voice-over narration |
| [Deployment & Testing](Deployment-and-Testing) | Local dev, Docker Compose, Vercel, Cloud Run, Pytest, Vitest & Playwright |

## Python Environment (`pip`) Setup

```bash
# Backend API & Async Database
pip install -r backend/requirements.txt

# AI Dataset & Chart Visualization Dependencies
pip install ultralytics torch torchvision onnxruntime opencv-python matplotlib numpy pillow
```

> **Safety & Transparency Note:** Visual AI detection checks visible helmet presence and visible chin-strap cues only. When trained weights are absent, StrapCheck operates in clearly labelled **Demonstration Mode** and never fabricates trained predictions or interferes with motorcycle engine controls.
