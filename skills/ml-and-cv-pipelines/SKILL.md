---
name: ml-and-cv-pipelines
description: >-
  Use when building, converting, evaluating, or serving machine learning,
  computer vision (YOLO, OpenCV, PyTorch, TensorFlow, ONNX Runtime), or VLM
  pipelines to prevent data leakage, coordinate bugs, and inference bottlenecks.
---

# ML, Computer Vision & Model Serving Pipelines

## 1. Dataset Integrity & Leakage Prevention
- Split train/validation/test sets by **entity, session, vehicle, or video ID**—never randomly split adjacent frames or augmented copies from the same source across train and eval splits.
- Pin random seeds across Python, NumPy, and ML frameworks, and record dataset version, class map, preprocessing config, and metric snapshots alongside every model artifact.
- Validate datasets before training: detect corrupt/unreadable images, missing label files, duplicate samples, and severe class imbalance early.

## 2. Coordinate, Label & Preprocessing Invariants
- State bounding-box formats explicitly in types and function names—never mix normalized YOLO (`cx, cy, w, h`), COCO (`x_min, y_min, w, h`), and Pascal VOC (`x1, y1, x2, y2`) implicitly.
- Assert coordinate invariants during conversion and augmentation (`0 <= x1 < x2 <= width`, normalized values in `[0, 1]`, valid class IDs within `0..num_classes-1`).
- Keep image preprocessing identical between training and serving: explicitly handle RGB vs. BGR (OpenCV defaults to BGR), EXIF orientation normalization, letterbox padding vs. stretch resize, and normalization mean/std.

## 3. Model Export & Numerical Parity
- When exporting PyTorch/Ultralytics/TensorFlow models to **ONNX** or TensorRT, explicitly document input/output tensor names, shapes (static vs. dynamic batch), and dtypes.
- Run a **parity test** comparing source-framework outputs against exported ONNX Runtime outputs on a fixed golden fixture set (checking max absolute diff and top-K/IoU agreement) before deploying.

## 4. Production Inference & VLM Serving
- Load model weights and ONNX Runtime sessions **once at application startup** (shared singleton/lifespan resource)—never per request.
- Keep CPU/GPU-bound inference off async web server event loops (e.g., FastAPI): offload to a bounded thread/process pool or dedicated inference worker queue so healthchecks and concurrent requests stay responsive.
- Enforce strict image dimension/byte-size caps, per-request timeouts, bounded batching, and structured output validation (Pydantic/JSON schema) for VLM responses; include `model_version` in inference responses for traceability.

## 5. Verification
- Run automated dataset conversion checks (coordinate bounds, class ID range, visual overlay spot-check on sample frames).
- Run source-vs-ONNX numerical parity tests and verify inference endpoint latency/memory under concurrent requests.
