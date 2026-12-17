# System Architecture

StrapCheck AI unifies browser/mobile computer vision, guided pre-ride verification, optional ESP32 smart helmet sensors, and consent-based safety analytics.

![StrapCheck Dual-Stage & Edge Privacy Overview](assets/gallery/17_edge_privacy_shield.png)

## End-to-End Platform Diagram

```mermaid
flowchart LR
    Web["React + TypeScript + Vite Web App"] -->|HTTPS / REST / WS| API["FastAPI Backend"]
    Android["Kotlin + Jetpack Compose Mobile"] -->|TFLite + REST| API
    ESP["ESP32 Smart Buckle (BLE / MQTT)"] -->|Telemetry| Web
    ESP -->|Authenticated Telemetry| API
    API --> AI["AI Inference Engine (ONNX / PyTorch / Demo)"]
    API --> DB["PostgreSQL / Supabase (18 Tables + RLS)"]
```

## AI Safety Verification Workflow

```mermaid
flowchart TD
    A["Open StrapCheck App"] --> B["Activate Camera / Optional ESP32 Sensor"]
    B --> C["AI Helmet & Visible Chin Strap Assessment"]
    C --> D{"Confidence >= 0.72 & Good Lighting?"}
    D -- Yes --> E["Prompt Manual Two-Finger Strap Check"]
    D -- No --> F["Attention Required / Unable to Verify"]
    F --> G["Multilingual Voice Alert + Rescan"]
    G --> B
    E --> H["Compute 0-100 Score & Record Safety Check"]
```

## Core Design Boundaries
1. **No Engine Interference:** Neither software nor hardware connects to motorcycle ignition, starter relays, or braking systems.
2. **No Ride Safety Guarantee:** Outcomes report `checks_completed`, `attention_required`, or `unable_to_verify`—never claiming a ride is guaranteed safe.
3. **Ephemeral Camera Frames:** Video frames are processed locally or transiently in memory and are not retained by default.
