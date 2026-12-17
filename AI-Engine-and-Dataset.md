# AI Engine & Dataset Architecture

## Dual-Stage Pipeline

![Dual-Stage AI Pipeline](assets/gallery/18_dual_stage_ai_pipeline.png)

1. **Stage 1 — YOLOv8n Object Detector (`ai-engine/training/train_yolo.py`):** Localizes `rider_head_helmet`, `rider_head_no_helmet`, `passenger_head_helmet`, `passenger_head_no_helmet`, and `chin_strap_roi`.
2. **Stage 2 — MobileNetV3 Chin-Strap Classifier (`ai-engine/training/train_strap_classifier.py`):** Classifies the sub-mental ROI into 4 classes:
   - `Strap appears fastened`
   - `Strap appears unfastened`
   - `Strap not visible`
   - `Verification uncertain`

## Asymmetric Safety-Weighted Loss

Misclassifying an **unfastened** strap as **fastened** (False Acceptance) creates severe safety risk. StrapCheck applies class weights:

```python
# [fastened, unfastened, not_visible, uncertain]
weights = torch.tensor([1.0, 2.8, 1.5, 1.3], dtype=torch.float32)
criterion = nn.CrossEntropyLoss(weight=weights)
```

## Dataset Annotation & Rider-Grouped Splitting

![Dataset Annotation Schema](assets/gallery/20_dataset_annotation_schema.png)

To prevent identity or helmet leakage across splits, `split_by_rider_group` hashes `rider_group_id` via SHA-256 into `70%` train, `15%` validation, and `15%` test buckets.

## `pip` Installation for AI Engine

```bash
pip install ultralytics torch torchvision onnxruntime opencv-python numpy pillow matplotlib
```
