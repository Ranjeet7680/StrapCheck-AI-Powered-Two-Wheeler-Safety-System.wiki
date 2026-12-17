# Research Paper: StrapCheck AI

**Title:** *StrapCheck AI: Dual-Stage Computer Vision and ESP32 Sensor Fusion for Pre-Ride Two-Wheeler Helmet and Chin-Strap Verification*  
**Author:** Ranjeet Kumar

---

## Abstract

Conventional automated helmet enforcement systems predominantly detect helmet shell presence while overlooking whether the chin strap is fastened or whether a pillion passenger is protected. An unfastened chin strap allows the helmet to rotate or detach during sudden deceleration or impact. **StrapCheck AI** presents a preventive pre-ride safety platform integrating a dual-stage computer vision pipeline (YOLOv8n head/chin-strap ROI localization + asymmetric-loss MobileNetV3 chin-strap classifier), optional passive ESP32 smart buckle telemetry (Hall closure, FSR tension, and MPU6050 IMU), multilingual voice guidance, and consent-first emergency SOS. Under a controlled 1,200-sample prototype/synthetic evaluation benchmark, the safety-weighted classifier achieves **98.65%** fastened precision, **0.9022** F1 score, **1.84%** unfastened False Acceptance Rate (FAR), and **24.64 ms** mean inference latency.

---

## 1. Dual-Stage Vision & Asymmetric Loss

![Dual-Stage AI Pipeline](assets/gallery/18_dual_stage_ai_pipeline.png)

To minimize dangerous False Acceptance (predicting an unfastened strap as fastened), the Stage-2 classifier applies asymmetric cross-entropy class weights:

```text
w = [fastened: 1.0, unfastened: 2.8, not_visible: 1.5, uncertain: 1.3]
```

Any frame failing minimum lighting (`mean luma < 55`) or confidence threshold (`tau = 0.72`) is routed to `Verification uncertain`, prompting the rider to perform a manual **Two-Finger Tension Inspection**.

## 2. Prototype Evaluation Results

> *Note: Metrics below reflect a controlled 1,200-sample synthetic/prototype benchmark (`data/strapcheck_prototype_eval_dataset.csv`), not clinical field trials.*

| Metric | Standard CE Baseline | StrapCheck Safety-Weighted |
|---|---:|---:|
| Precision (`Fastened`) | 87.00% | **98.65%** |
| Recall (`Fastened`) | 89.00% | 83.11% |
| F1 Score | 0.8800 | **0.9022** |
| **Unfastened FAR (Lower = Safer)** | 11.20% | **1.84%** |
| Mean Latency | — | **24.64 ms** |

![Model Comparison Bar Chart](assets/charts/bar_model_comparison.png)

![Normalized Confusion Matrix](assets/charts/confusion_matrix_strap.png)

## 3. Hardware Sensor Fusion & Privacy Boundaries

![ESP32 Smart Buckle](assets/gallery/06_esp32_smart_buckle.jpg)

The optional ESP32 module reads Hall-effect buckle closure, FSR tension, and 6-axis acceleration over BLE GATT (`1 Hz`) with **zero electrical connection to motorcycle ignition or braking controls**. Raw camera frames remain ephemeral and are never persisted by default.

*(Full Markdown & IEEE LaTeX sources are available in `docs/RESEARCH_PAPER.md` and `docs/research_paper.tex`.)*
