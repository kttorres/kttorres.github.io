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
For the interior swarm, 15 YOLO models (YOLOv8 to YOLO12; nano, small and medium) were trained on a thermal-camera dataset and compared by accuracy and inference time. The best models reach mAP50-95 ≈ 0.55 and recall ≈ 0.84; YOLO11-nano offers ≈ 0.52 mAP50-95 at ≈ 0.15 s inference.

![Thermal human detection](/images/projects/thermal-human-detection.jpg)

![mAP vs inference time](/images/projects/yolo-map-vs-inference.jpg)

![Nano models recall](/images/projects/yolo-nano-recall.jpg){: width="48%"} ![Nano models mAP](/images/projects/yolo-nano-map.jpg){: width="48%"}

![Best 3 models mAP](/images/projects/yolo-best3-map.jpg){: width="48%"} ![Best 3 models recall](/images/projects/yolo-best3-recall.jpg){: width="48%"}

![YOLO11 training on thermal dataset](/images/projects/thermal-yolo11-training.jpg)

![Small drone used in the indoor demos](/images/projects/karen-tello-drone.png){: width="320"}
