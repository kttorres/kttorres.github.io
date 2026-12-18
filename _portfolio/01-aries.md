---
title: "ARIES – Multi-UAV reconnaissance, exploration and inspection after disasters"
excerpt: "Hybrid single + multi-UAV system: PyBullet simulation, multi-agent RL (MAPPO), frontier exploration and YOLO damage detection.<br/><img src='/images/projects/aries-sim-arena.png' width='420'>"
collection: portfolio
permalink: /portfolio/aries/
---

**Role:** lead author / researcher engineer, CTI-ESPOL – Smart Environments Technologies Lab (TAI) · 2024 – present
**Paper:** [ACM UbiComp/ISWC 2025 Companion](https://dl.acm.org/doi/abs/10.1145/3714394.3756181)

ARIES combines a single UAV for exterior reconnaissance with a cooperative swarm of small UAVs for interior exploration and structural damage inspection of buildings after a disaster.

### 0. Architecture and platforms

![ARIES architecture](/images/projects/aries-architecture.jpg)

* **Exterior inspection:** DJI Matrice 100 with onboard Raspberry Pi, Zenmuse X3 camera and DJI Guidance System: initial flyover with 3D environment reconstruction, waypoint generation, TSP path planning and D\* Lite path updates while searching for damage.
* **Interior inspection:** Bitcraze Crazyflie 2.x swarm with Multi-ranger deck and thermal camera, connected to a ground-control station and local server.
* **Swarm path optimisation** (RRT\*, A\*, Voronoi) and **dynamic navigation** with artificial potential fields; **YOLO** for human detection.

![DJI Matrice 100](/images/projects/dji-matrice100.jpg){: width="300"}

<video controls muted loop playsinline preload="metadata" poster="/images/projects/crazyflie-test-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/crazyflie-test.mp4" type="video/mp4"></video>

### 1. Simulation environments (PyBullet)
Custom PyBullet arenas with obstacles and indoor layouts, configured to mirror indoor physics and the drones’ sensors, are used to plan and test the swarm’s exploration.

<video controls muted loop playsinline preload="metadata" poster="/images/projects/aries-multi-uav-pybullet-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/aries-multi-uav-pybullet.mp4" type="video/mp4"></video>

<video controls muted loop playsinline preload="metadata" poster="/images/projects/aries-indoor-simulation-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/aries-indoor-simulation.mp4" type="video/mp4"></video>

<video controls muted loop playsinline preload="metadata" poster="/images/projects/aries-multi-uav-pybullet-2-poster.jpg" style="width:100%;max-width:820px"><source src="/files/videos/aries-multi-uav-pybullet-2.mp4" type="video/mp4"></video>

### 2. Multi-agent reinforcement learning (MAPPO + LSTM + safety shield)
After the paper, I extended the simulation with multi-agent reinforcement learning: a shared PPO policy (MAPPO) with LSTM memory and a safety shield was trained with **Ray RLlib / Tune** for ~8M environment steps. Training curves (episode reward max / mean / min) from several runs:

![MAPPO training run](/images/projects/mappo-training-run-c.png)
![MAPPO training run](/images/projects/mappo-training-run-a.png)

<details><summary>More training runs</summary>

![MAPPO training run](/images/projects/mappo-training-run-b.png)
![MAPPO training run](/images/projects/mappo-training-run-d.png)

</details>

### Swarm path planning: RRT vs RRT\*
Planning was evaluated for swarms of 2, 4, 6 and 8 drones.

![RRT swarm planning](/images/projects/swarm-rrt.jpg){: width="48%"} ![RRT* swarm planning](/images/projects/swarm-rrt-star.jpg){: width="48%"}

### 3. Frontier exploration and point-of-interest inspection
![Frontier exploration running in PyBullet with live exploration map](/images/projects/pybullet-frontier-workstation.jpg)

Occupancy-grid mapping with frontier-based exploration; each agent's path and the inspected points of interest are shown (71.4% of the area explored at 40.3 s, target found).

![Frontier exploration map](/images/projects/frontier-exploration-map.png)

### 4. Damage detection
See [Structural defect detection with YOLO](/portfolio/defect-detection/).

### 5. Dissemination
![ARIES poster, ESPOL 2026](/images/projects/aries-poster-espol-2026.jpg){: width="420"}
