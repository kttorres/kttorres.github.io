---
title: "Structural defect detection (cracks & spalling) with YOLO on UAVs"
excerpt: "Benchmark of 15 YOLO variants for real-time crack and spalling detection on constrained hardware; field flights and onboard demos.<br/><img src='/images/projects/uav-crack-detection-field-poster.jpg' width='420'>"
collection: portfolio
permalink: /portfolio/defect-detection/
---

**Tools:** YOLO, TensorFlow, OpenCV, DJI and small indoor drones · TAI-ESPOL

I benchmarked **15 YOLO variants**, measuring latency and energy trade-offs to choose models that can run in real time on constrained hardware.

**Field test – UAV flight over a damaged building façade:**

<video controls muted loop playsinline preload="metadata" poster="/images/projects/uav-crack-detection-field-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/uav-crack-detection-field.mp4" type="video/mp4"></video>

**Onboard camera of a small drone – crack and spalling detection:**

<video controls muted loop playsinline preload="metadata" poster="/images/projects/onboard-crack-detection-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/onboard-crack-detection.mp4" type="video/mp4"></video>

<video controls muted loop playsinline preload="metadata" poster="/images/projects/onboard-spalling-detection-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/onboard-spalling-detection.mp4" type="video/mp4"></video>

### Human detection on thermal imagery
YOLO11 models trained on a thermal-camera dataset (mAP50 ≈ 0.85 during training) for the interior swarm.

![YOLO11 training on thermal dataset](/images/projects/thermal-yolo11-training.jpg)

![Small drone used in the indoor demos](/images/projects/karen-tello-drone.png){: width="320"}
