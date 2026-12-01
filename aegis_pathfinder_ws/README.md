# AEGIS-PATHFINDER
**Autonomous Edge-AI, GPS-Denied Tactical UAV Swarm & Soldier-Escort System**

---

## What Is AEGIS-PATHFINDER?

**AEGIS-PATHFINDER** is an onboard, hardware-agnostic Edge-AI autonomy and swarm intelligence software stack for tactical micro-UAVs operating in **GPS-denied, spoofed, and heavy Electronic Warfare (EW)** environments.

- **Target Compute & Middleware:** NVIDIA Jetson Orin Nano (8GB) · Ubuntu 24.04 · ROS 2 (Humble / Jazzy) · PX4 Autopilot (`uXRCE-DDS` / MAVLink) · Gazebo Harmonic SITL
- **Core Design Rule:** Zero reliance on continuous GPS, cloud links, or live ground-station video streaming. Every perception, 3D mapping, trajectory prediction, and tactical decision loop runs **onboard at the edge** (`< 80 ms` end-to-end latency).

---

## Core System Objectives (The 6 Functional Modules)

### 1. GPS-Denied Hybrid Spatial Navigation (Macro + Micro)
* **Objective:** Keep the drone flying accurately and safely when satellite navigation is jammed or spoofed—both across open terrain and inside tight urban/indoor corridors.
* **How It Works:**
  1. **Instant Jam/Spoof Rejection (`< 100 ms`):** Continuously monitors GNSS SNR, satellite count, and IMU-vs-GPS innovation residuals. The moment jamming or spoofing is detected, GNSS is rejected and default "docile hover" fail-safes are overridden with **Autonomous Evade-and-Proceed**.
  2. **Macro Localization (Pre-Loaded Briefing Map):** Uses a compressed, pre-loaded `10km × 10km` georeferenced satellite orthophoto + 3D Digital Elevation Model (DEM) for cross-view visual terrain/contour matching (`1–5 Hz`) to reset global drift without satellites.
  3. **Micro Spatial Reconstruction (15-Frame Sliding Window):** Buffers **15 synchronized RGB-D/stereo frames + IMU poses** (`20–30 Hz`) to build a local 3D occupancy/voxel grid centered at `(0, 0, 0)`. Fuses downward optical flow + 1D LiDAR for a `±2 cm` altitude lock over featureless terrain.

---

### 2. "Pathfinder" Friendly Escort & 2–3s Trajectory Prediction
* **Objective:** Act as an autonomous aerial "third eye" that stays ahead/above a moving squad leader without lagging behind sharp turns around building corners or colliding with obstacles.
* **How It Works:**
  1. **Persistent Re-ID Lock:** Identifies and tracks the designated friendly lead soldier ("Pathfinder") using appearance embeddings, tactical markers, or passive IR/visual tags.
  2. **Gravity-Aligned 3D Vectoring:** Converts 2D bounding boxes + stereo depth into relative 3D coordinates `(x_s, y_s, z_s)`, rotated into a gravity-aligned local frame using the flight controller's live quaternion (so drone pitch/roll in wind never mimics soldier motion).
  3. **2–3 Second Lookahead:** Feeds `(x_s, y_s, z_s)` into a 6-state Extended Kalman Filter (EKF) + kinematic gate (to prevent ID swaps when crossing teammates or exiting cover) to forecast positions at `t + 1s`, `t + 2s`, and `t + 3s`.
  4. **Safe Standoff Control:** Sends `SET_POSITION_TARGET_LOCAL_NED` setpoints to PX4 to hold a collision-free overwatch offset (e.g., `5 m` behind, `3 m` above/flanking the predicted path).

---

### 3. Over-Watch Occlusion / Behind-Wall Threat Alerting
* **Objective:** Use the drone's elevated vantage point to detect hidden threats behind walls or cover that ground soldiers cannot see, and automatically count hostiles once clear line-of-sight opens.
* **How It Works:**
  1. **Stage 1 — Subtle Motion / Thermal-Bleed Trigger:** Runs homography-stabilized, ego-motion-compensated optical flow behind detected wall/cover boundaries to spot micro-movements (rifle barrels, helmet edges, shadow shifts, or thermal bleed). High-frequency repetitive motion (e.g., swaying leaves or dust `> 2.5 Hz`) is filtered out to prevent false alarms.
  2. **Stage 2 — Overhead Climb & Headcount:** Autonomously climbs `5–10 m` or shifts laterally using the local 3D voxel map to gain a top-down line of sight, then runs TensorRT YOLOv8/v11-nano + ByteTrack (EO/IR) to count distinct hostiles without double-counting and pushes concise alerts (e.g., `"3 Hostiles Behind Wall — 18m Front-Left"`) to the squad tablet.

---

### 4. Decentralized Edge-AI Swarm & Mesh Intelligence
* **Objective:** Eliminate single points of failure so the team continues operating coherently even when operator RF links or inter-drone mesh links are severed.
* **How It Works:**
  * **Onboard Independent Brains:** Every drone runs its own full perception and decision stack—no central ground server or master dependency required.
  * **Peer-to-Peer Collective Map Sharing:** Drones exchange compact state packets (local 3D obstacle updates, threat coordinates, friendly positions) over a low-bandwidth, frequency-hopping local mesh.
  * **Graceful Degradation Under Jamming:** If operator RF drops, drones execute their **pre-loaded mission JSON**. If the inter-drone mesh partitions, isolated drones continue solo using local VIO + briefing rules and resync state when links reconnect.

---

### 5. Dynamic Friendly Link-Up & Mission Re-Tasking
* **Objective:** Allow scouting or separated drones to adapt their mission mid-flight when they encounter friendly ground forces.
* **How It Works:**
  * If a drone in `AREA_SEARCH` or `EVADE_AND_PROCEED` encounters and verifies friendly troops in the field, its onboard state machine dynamically switches objectives—for example, transitioning directly into `PATHFINDER_ESCORT` or `PERIMETER_OVERWATCH` for that unit without waiting for HQ commands.

---

### 6. Stranded / Injured Soldier Overwatch & Store-and-Forward HQ Alert
* **Objective:** Detect stranded or injured friendly personnel without triggering false alarms on troops taking cover, protect them from above, and guarantee HQ notification even in comms-blackout zones.
* **How It Works:**
  * **Multi-Condition Temporal Gate:** Flags a casualty only when **all** conditions hold: prolonged immobility (`> 20 s` zero voluntary movement) + `DOWNED` posture classification + non-combat-stance check (preventing false alerts on soldiers lying prone in ambush).
  * **Protective Overwatch & Delay-Tolerant Exfiltration:** The drone holds overhead overwatch (`CASUALTY_OVERWATCH`) and queues a compressed high-priority casualty packet (local/map coordinates, timestamp, severity, snapshot) in a **store-and-forward buffer**, flushing it to HQ the instant any multi-hop relay window opens.

---

## Real-World Field Safeguards Built Into the Stack

| Field Failure Mode | Engineering Safeguard |
| :--- | :--- |
| **Ego-motion confusion** (wind tilt looks like soldier sprint) | Rotate body-frame detections with live FC quaternion before EKF prediction |
| **Featureless terrain / lighting whiplash** (VIO drift) | Fuse downward optical flow + 1D LiDAR altitude lock (`±2 cm`) with IMU |
| **Rolling-shutter "jello" & vibration blur** | Global-shutter stereo (D435i / OAK-D), TPU dampers, homography stabilization |
| **Behind-wall & casualty false alarms** | Reject `> 2.5 Hz` foliage flicker; enforce `> 20 s` downed non-combat temporal gate |
| **Re-ID loss behind pillars / crossing teammates** | Kinematic trajectory gating around EKF forecast + optional passive IR/visual tag |
| **End-to-end latency making 2–3s prediction stale** | TensorRT FP16/INT8 + async threads (30 Hz VIO/avoidance, 10–15 Hz analytics) |
| **Motor EMI corrupting magnetometer yaw** | Disable mag reliance under jam (use VIO yaw), twisted ESC leads, Faraday shield |
| **Battery voltage sag during rapid evasive climbs** | Dedicated isolated 5V/12V 8A+ buck-boost regulator + 1000µF low-ESR capacitor |

---

## Workspace Architecture (`aegis_pathfinder_ws`)

| Package | Responsibility |
| :--- | :--- |
| `aegis_interfaces` | Custom ROS 2 messages (`JamStatus`, `SoldierTrack`, `ThreatAlert`, `SwarmPacket`, `CasualtyAlert`) |
| `vio_spatial_mapper` | `gnss_jam_guard_node` (`< 100 ms` jam/spoof guard) & `spatial_mapper_node` (15-frame `(0,0,0)` voxel mapper + PX4 VIO bridge) |
| `pathfinder_tracker` | `pathfinder_tracker_node` (gravity-aligned Re-ID, 6-state EKF 1–3s predictor, kinematic gate, PX4 standoff setpoints) |
| `overwatch_threat_detector` | `overwatch_detector_node` (stabilized behind-wall motion trigger, vantage climb request, YOLOv8/ByteTrack headcount) |
| `swarm_mesh_orchestrator` | `mission_orchestrator_node` (pre-loaded mission JSON state machine, P2P mesh, friendly re-tasking, store-and-forward casualty relay) & `jammer_fault_injector_node` (SITL EW fault injector) |

---

## Quickstart (Ubuntu 24.04 / ROS 2 Humble or Jazzy)

```bash
cd aegis_pathfinder_ws
colcon build --symlink-install
source install/setup.bash

# Run core algorithm unit tests
colcon test --packages-select vio_spatial_mapper pathfinder_tracker overwatch_threat_detector swarm_mesh_orchestrator

# Launch full stack in simulation (with optional GNSS jam fault injection)
ros2 launch launch/aegis_sim.launch.py inject_gnss_jam:=false
```
