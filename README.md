<p align="center">
  <img src="amrita.png" alt="Amrita Vishwa Vidyapeetham" width="380"/>
</p>

<h1 align="center">Vision-Language UAV Disaster-Rescue System</h1>
<p align="center"><b>Natural-language mission → autonomous search → survivor localisation → debris avoidance → safe return</b><br/>
ROS 2 Jazzy · PX4 Autopilot · Gazebo Harmonic · local VLM/LLM &nbsp;|&nbsp; <b>Simulation only — nothing has flown on real hardware</b></p>

> **How to read this report.** Every capability is tagged **I** (implemented in code), **U** (unit-tested),
> **S** (flown in simulation) or **D** (demonstrated inside an integrated mission). Anything not tagged is not
> claimed. Numbers come from result files in this repository; illustrative numbers are labelled *illustrative*.
> The previous concept-stage README (ORB-SLAM3, Grounding DINO, semantic memory) is preserved in
> [docs/README_original_concept.md](docs/README_original_concept.md) — those components were **not built**.

## Contents

1. [Project identity](#1-project-identity) · 2. [Abstract](#2-abstract) · 3. [Introduction](#3-introduction) ·
4. [Problem statement](#4-problem-statement) · 5. [Toy example](#5-toy-example-the-whole-system-in-one-page) ·
6. [System architecture](#6-system-architecture) · 7. [Methodology and implementation](#7-methodology-and-implementation) ·
8. [Mathematics and physics](#8-mathematical-formulation-and-physics) · 9. [ROS 2 interfaces](#9-ros-2-topics-and-interfaces) ·
10. [Installation and setup](#10-installation-and-beginner-setup-guide) · 11. [Results](#11-results-and-evaluation) ·
12. [Figures](#12-figures-and-visualisations) · 13. [Repository guide](#13-repository-guide) ·
14. [Limitations and future work](#14-limitations-and-future-work) · 15. [Conclusion](#15-conclusion) ·
16. [References](#16-references-and-study-material) · 17. [Glossary](#17-glossary) · 18. [Learning path](#18-a-beginners-learning-path)

Supporting documents: [mathematical_foundations](docs/mathematical_foundations.md) ·
[ros2_topics](docs/ros2_topics.md) · [evaluation_results](docs/evaluation_results.md) ·
[README_AUDIT](README_AUDIT.md) (what could not be verified).

---

## 1. Project identity

| | |
|---|---|
| **Title** | Vision-Language UAV Navigation — autonomous UAV disaster-rescue system (simulation) |
| **Institution** | Amrita Vishwa Vidyapeetham (logo: `amrita.png`, the official asset already in this repository) |
| **Course / semester** | Semester 5 engineering project |
| **Department / campus / academic year** | `TODO(team): fill in` |
| **Faculty guide** | `TODO(team): name, designation, e-mail` |
| **Repository** | <https://github.com/sandhiyaa031/Drones_S5_CD9_Vision_Language_UAV_Navigation> |
| **Base paper** | Wang et al., *Towards Realistic UAV Vision-Language Navigation: Platform, Benchmark, and Methodology*, ICLR 2025 — [arXiv:2410.07087](https://arxiv.org/abs/2410.07087) · local copy (outside the Git repository): `../base paper/ICLR-2025-…-Paper-Conference.pdf` |

| S. No. | Name | Roll number | E-mail |
|---|---|---|---|
| 1 | Jenishaa Bharathi M | CB.SC.U4AIE24221 | cb.sc.u4aie24221@cb.students.amrita.edu |
| 2 | Naveen K | CB.SC.U4AIE24235 | cb.sc.u4aie24235@cb.students.amrita.edu |
| 3 | Pooja N | CB.SC.U4AIE24242 | cb.sc.u4aie24242@cb.students.amrita.edu |
| 4 | Pranesh M | CB.SC.U4AIE24345 | cb.sc.u4aie24345@cb.students.amrita.edu |
| 5 | Sandhiya D | CB.SC.U4AIE24353 | cb.sc.u4aie24353@cb.students.amrita.edu |

(Team details are copied from the repository's previous README; confirm them before submission.)

**Relation to the base paper.** The paper builds an end-to-end multimodal-LLM navigator for UAVs and a benchmark. This
project takes the *task* (language-conditioned UAV search) but builds a **modular, safety-gated pipeline** and does
**not** implement the paper's method, dataset or benchmark.

---

## 2. Abstract

After a building collapse, small UAVs can search places responders cannot reach, but they must find survivors while
debris is still falling and while a language instruction from an operator must be turned into something safe to fly.
This project is an autonomous UAV rescue system built on ROS 2 Jazzy, the unmodified PX4 autopilot and Gazebo
Harmonic. An operator's sentence is converted by a rule-based or local-LLM interpreter into a validated mission; a
mission manager gates take-off on preflight checks; a search planner covers the area with overlapping lanes; a
colour/shape detector proposes survivor candidates that a local vision-language model (VLM) may confirm; an extended
Kalman filter turns image detections into 3-D positions with uncertainty; an upward depth camera feeds a
detect–track–predict–assess–avoid chain for falling debris; a 2-D lidar SLAM map supports A\* route planning in the
village and urban worlds; and a single flight controller, the **only** node allowed to command PX4, validates every
proposal and enforces safety failsafes. The evaluation is entirely simulated and scored offline against ground truth.
Verified results include: 552 passing unit tests; 12/12 repeated integrated missions completed and landed with survivor
errors typically 0.1–0.2 m and 0 box collisions; 9 VLM-confirmed survivor instances with 0 false confirmations in seven
live-VLM missions; and 8 fault-injection types all ending in a safe landing. Limitations are substantial: simulation
only, GNSS-aided flight (not GPS-denied), a detector tuned to one simulated manikin, a small VLM that rejects some true
survivors, ≈ 0.9 s minimum warning for debris avoidance, a 2-D SLAM slice that is inaccurate in repetitive urban
geometry, and no live-VLM demonstration in the urban world.

---

## 3. Introduction

**The problem.** In a collapsed building the first hours decide survival, yet rubble is unstable and secondary collapse
drops concrete and masonry onto anything below. A **UAV** (unmanned aerial vehicle, here a quadrotor) can fly over
rubble and carry a camera. Three things make autonomy hard:

* **Finding people.** A survivor is small, partly hidden, and looks like many other orange objects. A fast detector
  proposes *candidates*; deciding whether a candidate is a person is a semantic question, which is why a
  **vision-language model (VLM)** — a neural network that answers questions about an image — is used as an optional
  second opinion.
* **Not being hit.** Falling debris moves in 3-D and must be *seen, tracked, predicted and avoided* within about one
  second.
* **Telling the drone what to do.** Responders speak, they do not write waypoints. A **natural-language**
  interface lowers the barrier but is dangerous if a misunderstanding can switch off safety, so every interpretation is
  cross-checked and the operator sees a read-back.

**Roles of the subsystems.** *Perception* turns pixels into candidates and obstacles; *localisation* turns candidates
into 3-D positions with error bars; *navigation* chooses routes through mapped space; *autonomy* (mission manager,
planners) decides what to do next; *flight control* turns decisions into safe motion commands. **PX4** (open-source
autopilot firmware) performs the fast stabilisation loops. Technical terms are collected in the [glossary](#17-glossary).

---

## 4. Problem statement

**Input.** One English sentence (e.g. "Search the collapsed building for survivors and avoid falling debris.") and a
simulated environment.

**Required outputs.** A validated mission and read-back; autonomous take-off, search and return; survivor candidates
with 3-D positions and uncertainty; avoidance of falling debris; mission status; a JSON mission report; safe landing.

**Constraints and assumptions.** Flight altitude is fixed per mission (5–6 m in the worlds flown); areas are rectangles
named in a catalogue; GNSS is available to PX4; the only survivor appearance is one orange-clothed manikin; sensors
are noise-free in the Gazebo simulation (depth, camera); one vehicle.

| In scope | Explicitly out of scope |
|---|---|
| Exterior search of rubble fields, alleys, courtyards, streets | Interior of standing structures (two flights hit slabs there) |
| Falling-debris avoidance inside the measured envelope | Hard-acceleration transit, laterally thrown debris with < 1 s of flight |
| 2-D SLAM slice for obstacle routing | GPS-denied flight; 3-D SLAM; ORB-SLAM3; semantic memory |
| Simulation (Gazebo + PX4 SITL) | Real hardware, wind, sensor noise models, multi-UAV |

**Objectives and measurable criteria (with evidence status).**

| Objective | Criterion | Status |
|---|---|---|
| Mission from a sentence, safely | no unsafe acceptance on 50 instructions | **0 unsafe** (rules and model); 24/30 and 23/30 held-out correct — [evaluation](docs/evaluation_results.md) |
| Complete search and return | mission completes and lands, no failsafe | 12/12 integrated repeats; 10/10 urban exterior batch; failures kept (§11) |
| Locate survivors | horizontal error ≲ 0.5 m | median 0.085 m (site repeats); 0.04–0.57 m (Phase 8); 1.07 m worst urban entry |
| Confirm survivors without false positives | 0 confirmed non-survivors | 0 in 7 live-VLM missions + village VLM flights (small samples) |
| Avoid debris | no box within 0.40 m (surface) | 0 collisions in 36 boxes (repeats); 15/15 hover direct hits avoided (documented) |
| Safe under faults | lands after any single node loss | 8/8 fault types landed; 1 gap open (no report if the mission manager dies) |

---

## 5. Toy example: the whole system in one page

> **All numbers in this section are illustrative** (computed by calling the project's own functions on invented
> inputs, or by hand). They are **not** measured results. Real measurements are in §11.

**Instruction:** "Search the collapsed building for survivors and avoid falling debris."
Imagine a toy yard 12 m north × 8 m east, one survivor lying 0.4 m above the ground at (6, 3) m from take-off, and
a 0.4 m concrete box that will fall.

| # | Step | What happens (toy values) | Code |
|---|---|---|---|
| 1 | **Interpret** | Text screen passes; interpreter fills nine fixed fields; the place name must appear in the sentence; "avoid falling debris" turns *debris protection required* on; area 12×8 m, altitude 5 m, 240 s budget. The operator sees a read-back and confirms. | `mission_language.py` |
| 2 | **Validate / gate** | Mission JSON `{"search_area":{"north":[0,12],"east":[0,8]},"altitude_m":5.0,"time_budget_s":240,"require_debris_protection":true}` is range-checked. Preflight needs: controller waiting, survivor perception and localiser streams < 2 s old, planner present, avoidance stream alive. Any failure → **refused, the vehicle never arms**. | `mission_logic.py` |
| 3 | **Start and take off** | `START` → PRESTREAM → Offboard → arm → TAKEOFF to 5 m (accepted when within 0.25 m). | `flight_controller.py` |
| 4 | **Plan coverage** | At 5 m the target plane is 4.1 m below: footprint half-extents 2.92 m × 3.89 m; lane spacing 3.89 m; 3 lanes at east = 1.33, 4.00, 6.67 m; 6 waypoints; 23.8 m ≈ 12 s at 2 m/s. | `search_planning.py` |
| 5 | **Detect** | Orange clothing region + skin-tone head + elongated shape: confidence $0.30+0.35+0.20=0.85$ (legs not visible). Reported only after 5 of the last 8 frames agree. | `survivor_detection.py` |
| 6 | **Confirm (optional)** | A crop is sent to the VLM (two questions). "Confirm" with confidence ≥ 0.6 → `SURVIVOR_CONFIRMED`; "reject" → `REJECTED_BY_VLM`. **Without a VLM nothing is ever confirmed**: the entry stays `UNVERIFIED_CANDIDATE`. | `survivor_confirmation.py`, `vlm_client.py` |
| 7 | **Localise** | From N = 4 m the survivor appears at pixel (640, 238): a ray 24° off straight-down. Cutting it with an assumed-height (0.9 m) plane gives (5.78, 3.00): 0.22 m off because the true height is 0.4 m. The planner flies a side-view detour; the view from N = 8 m triangulates to (6.00, 3.00). Reported uncertainty ≈ 0.2 m (0.2 m floor). | `survivor_localization.py` |
| 8 | **Debris appears** | A box 12 m above, falling at 6 m/s, 0.3 m off the vertical, is detected, tracked (Kalman filter with gravity) and predicted. Ballistic impact time $\tau=1.07$ s; closest approach 0.30 m < contact radius 0.68 m → **CRITICAL**. (Constant velocity would say 2.0 s.) | `debris_*.py` |
| 9 | **Avoid** | Of 19 candidate sidesteps, e.g. "north-west 4 m" is rolled out through the vehicle response model (only 1.7 m of motion after 1 s). The lowest-cost feasible candidate is published as a *proposal*. | `debris_avoidance.py` |
| 10 | **Controller decides** | `flight_controller` accepts the proposal only if it is < 0.5 s old, finite, ≤ 6 m away and between 1.5 and 15 m altitude; it then sends it to PX4 instead of the mission setpoint and resumes the mission afterwards. | `avoidance_interface.py` |
| 11 | **Finish** | Area covered → mission manager sends `RETURN_HOME` → controller flies home → `NAV_LAND` → PX4 reports landed and disarmed → COMPLETE. | `mission_manager_node.py` |
| 12 | **Report** | `mission_report.json`: outcome, coverage, inspections, avoidance count, battery, and one entry per candidate with position, 1σ and label. | `mission_logic.py` |

Illustrative report entry: `{"label": "SURVIVOR_CONFIRMED", "north_m": 6.0, "east_m": 3.0, "horizontal_sigma_m": 0.21, "observations": 120}`.

---

## 6. System architecture

![Architecture](docs/figures/architecture.png)

*Simplified architecture (editable source: [docs/figures/architecture.drawio](docs/figures/architecture.drawio);
generator: [gen_architecture.py](docs/figures/gen_architecture.py)). Gazebo is the simulated world around the flight
stack; MuJoCo is a separate, simpler simulation and is **not** part of this architecture.*

**Data flow.** Instruction → *interpreter* → validated mission → *mission manager* (preflight gate, START) →
*search planner* → (*navigator* in SLAM worlds) → `flight_controller` → PX4. In parallel: *survivor detection* (camera →
candidate → optional VLM) → *localisation* → planner and report; *mapping* (lidar → SLAM → navigator) and *debris
chain* (depth → … → avoidance proposal → controller). Everything the controller receives is a proposal.

```mermaid
flowchart LR
  I["Instruction"] --> L["Interpreter<br/>rules or LLM"] --> M["Mission JSON"]
  M --> MM["Mission manager"]
  M -.-> SP["Search planner"]
  CAM["RGB camera"] --> SD["Survivor<br/>detection"] --> LOC["Localisation<br/>EKF"] --> SP
  SD <-.-> VLM["VLM<br/>optional"]
  LOC --> MM
  LID["Lidar"] --> SLAM["SLAM<br/>2-D map"] --> NAV["Navigator<br/>A*"]
  SP --> NAV --> FC["flight_controller<br/>only PX4 commander"]
  DEP["Depth camera"] --> DB["Debris chain<br/>detect, track, predict, risk"] --> AV["Avoidance<br/>proposal"] --> FC
  MM -- "START / RETURN" --> FC
  FC -- "/fmu/in" --> PX4["PX4 + XRCE-DDS"]
  PX4 -- "/fmu/out" --> FC
  PX4 --> GZ["Gazebo physics + sensors"]
  GZ --> CAM
  GZ --> LID
  GZ --> DEP
  MM --> R["Mission report"]
```

**Module responsibilities** (interfaces in §9):

| Module | Responsibility | Never does |
|---|---|---|
| `mission_language` (ground) | sentence → validated mission | output coordinates; clamp out-of-range values |
| `mission_manager` | preflight gate, START/RETURN_HOME, end-of-search rules, report | command PX4 |
| `search_planner` | coverage lanes, inspection detours | change altitude, arm, land |
| `navigator` | A\* on the SLAM map, return routing | fly the vehicle |
| `survivor_perception/localization` | candidates, 3-D position | command anything |
| `debris_*` chain | see, track, predict, assess, propose a sidestep | command PX4 |
| `flight_controller` | state machine, validation, safety monitor, **PX4 commands** | trust a proposal without checking it |

**Why only the flight controller commands PX4.** A single authority gives one place where every limit (range, age,
altitude, speed, freshness) is enforced and one place to audit. Planners may be wrong or stale; a proposal older than
0.5 s (avoidance) or 1.0 s (search goal) is ignored, and with no valid goal for 5 s the controller returns home by
itself. This rule was checked in the code: among the executables registered in `setup.py` and started by the scripts, only
`flight_controller` creates publishers on `/fmu/in/*`. (The legacy, unreferenced prototype `rescue_mission.py` also
does, but no entry point or script runs it.) A unit test also checks that the survivor node has no ground-truth input.

**How the pieces relate.** *PX4* runs the flight firmware (here as **SITL**, software-in-the-loop, unmodified source).
*Gazebo* simulates physics and sensors in lock-step with PX4. *Micro XRCE-DDS Agent* (`MicroXRCEAgent udp4 -p 8888`)
mirrors PX4's internal uORB topics to ROS 2 as `/fmu/out/*` and accepts `/fmu/in/*`. *ROS 2 Jazzy* connects the nodes;
`ros_gz_bridge` carries Gazebo camera/lidar topics into ROS. **QGroundControl** is *not* part of any recorded run: PX4
requires a ground-station data link before it will arm, and a small headless MAVLink heartbeat script
(`scripts/gcs_heartbeat.py`) supplies it. QGroundControl can be attached to PX4 SITL for monitoring but was not
exercised here.

---

## 7. Methodology and implementation

**Status key:** **I** implemented · **U** unit-tested · **S** flown in simulation · **D** demonstrated in an
integrated mission. Sources are under [`src/uav_autonomy/uav_autonomy/`](src/uav_autonomy/uav_autonomy/).

| # | Module | Problem solved | Input | Algorithm | Output → consumer | Source | Status |
|---|---|---|---|---|---|---|---|
| 1 | Language interpretation | sentence → safe mission | text; place catalogue | text screen; rules **or** Ollama `gemma3:4b`; number/place grounding; limits | mission JSON → mission manager (ground tool, not a node) | `mission_language.py` | I U S D |
| 2 | Mission manager | when to fly, when to stop, what to report | status, detections, locations, goals, battery | preflight gate; stop policies; watchdogs | `/mission/command`, `/mission/report` → controller, operator | `mission_logic.py`, `mission_manager_node.py` | I U S D |
| 3 | Coverage planning | cover an area, look at candidates from the side | pose, camera info, locations | footprint → overlapping lawnmower lanes; coverage grid; two-view inspection | `/planning/search/goal` → navigator/controller | `search_planning.py` | I U S D |
| 4 | Sensor acquisition | usable timed sensor data | Gazebo cameras/lidar; PX4 odometry | `ros_gz_bridge`; `UXRCE_DDS_SYNCT=0`; odometry interpolated to image time; lidar levelling | images, scans | `config/*.yaml`, `slam_bridge_node.py` | I S D |
| 5 | Survivor detection | candidate survivors in an image | `/camera/image_raw` | HSV colour masks + head/shape/leg cues; 5-of-8-frame confirmation | `/perception/survivor/detections` → localisation | `survivor_detection.py` | I U S D |
| 6 | VLM confirmation (**optional**) | person vs look-alike | crop of a stable track | two-step local VLM (describe, then decide); strict reply validation; async | semantic state in detections | `survivor_confirmation.py`, `vlm_client.py` | I U S D\* |
| 7 | 3-D localisation | pixel → position + σ | detections, odometry, camera info | ray–plane init + per-candidate EKF | `/perception/survivor/locations` → planner, manager | `survivor_localization.py` | I U S D |
| 8 | Debris detection | falling objects in 3-D | upward depth image, odometry | connected components, depth-jump split, back-projection, static filter | `detections_local` → tracker | `debris_detection.py` | I U S D |
| 9 | Tracking | identity + velocity | detections | 6-state Kalman filter with gravity; Mahalanobis gate; Hungarian assignment | `/perception/debris/tracks` → predictor, risk, avoidance | `debris_tracking.py` | I U S D |
| 10 | Prediction | where next 2 s | tracks | ballistic $p+vh+\tfrac12ah^2$, covariance propagation | `/predictions` → risk, avoidance | `debris_prediction.py` | I U S D |
| 11 | Collision risk | will it hit, when | tracks, predictions, UAV state | dense closest-approach search; contact/safety radii; 4 states | `/risk` → avoidance | `debris_risk.py` | I U S D |
| 12 | Avoidance / safe navigation | move out of the way, then resume | tracks, predictions, risk | 19 candidates on a fitted response model; constraints; cost | `/avoidance_command` (proposal) → controller | `debris_avoidance.py`, `navigation.py` | I U S D |
| 13 | SLAM / mapping | obstacle map, pose in map | lidar scans, odometry | `slam_toolbox` (2-D pose graph); levelled scans | `/map`, TF → navigator | `slam_bridge_node.py` + ROS package | I S D (village, urban) |
| 14 | Flight controller / PX4 interface | turn decisions into safe PX4 commands | PX4 telemetry, goals, proposals, commands | offboard state machine; validation; speed caps | `/fmu/in/*` → PX4 | `flight_controller.py` | I U S D |
| 15 | Safety | stop making things worse | position/velocity/acceleration | impact, jump, envelope, staleness checks; map-routed return; `NAV_LAND` | FAILSAFE → PX4 AUTO LAND | `flight_safety.py` | I U S D |
| 16 | Reports and logs | evidence | all of the above | JSON report; PX4 ULog verifier | `mission_report.json`, `verification.json` | `mission_logic.py`, `scripts/verify_ulog.py` | I U S D |

\* The VLM needs the NVIDIA GPU and `gemma3:4b` through Ollama. Many demos ran without it (then nothing is ever
confirmed). Live VLM confirmation appears in reports from the small world (Phase 16) and the village world only.

**Per-module notes (what a reviewer will ask).**

* **1 Interpretation.** The interpreter fills nine fixed fields and cannot emit coordinates. Safety-*increasing*
  options (debris protection, confirmed-only) switch on if **either** the model or the wording says so;
  safety-*decreasing* ones (stop at the first survivor) need **both**. Anything out of range is refused, never
  clamped. 0 unsafe acceptances on 50 instructions; a second task in an instruction ("…and deliver water") can still be
  dropped silently — only the operator read-back catches it.
* **2 Manager.** Phases INIT → PREFLIGHT → STARTING → TAKEOFF → SEARCH → RETURN → LANDING → COMPLETE, plus REFUSED and
  FAILSAFE. It ends the search on area covered, time budget, battery below the return fraction (default 0.25), lost
  survivor perception or localisation (3 s), lost debris protection, or (policy) first confirmed survivor.
  `objective_met` means landed safely **and** the search ended for a planned reason.
* **3 Coverage.** One rectangle, one altitude, constant heading; hand-given areas; inspection of up to 6 candidates
  (25 s each); skips targets the navigator reports unreachable.
* **5–6 Detection and VLM.** The detector is a *simulation baseline*, not a person detector: colour and shape for one
  manikin. Candidates become `UNVERIFIED_CANDIDATE`, `SURVIVOR_CONFIRMED`, `REJECTED_BY_VLM` or `LOW_CONFIDENCE`
  (< 15 frames).
* **7 Localisation.** Uses PX4's pose estimate — not SLAM and not simulator truth. Static targets only; flat-ground
  assumption for the first estimate.
* **8–12 Debris chain.** Measured envelope: ≈ 0.9 s of warning needed; the planner is not map-aware.
* **13 SLAM.** A 2-D occupancy slice at the 6 m flight altitude. PX4 still flies the vehicle with simulated GNSS: this
  is **not** GPS-denied flight. Navigation (A\*, 0.5 m cells, 1.75 m inflation, 1 s replanning, breadcrumb retrace
  fallback) uses it.
* **14–15 Control and safety.** Position setpoints only; the application does not implement PID (PX4 does).

---

## 8. Mathematical formulation and physics

Full derivations and worked numbers: [docs/mathematical_foundations.md](docs/mathematical_foundations.md). Below, each
model is tagged **[Implemented]** (the code does this; file named) or **[Background]** (textbook theory used to
explain it).

### A. Coordinate frames and transforms

PX4 local frame is **NED** (x north, y east, z down); body frame FRD; Gazebo world ENU; the camera model uses
$+X$ along the optical axis. World→local with take-off point $(x_0,y_0,z_0)$ [Implemented]:
$n=y_w-y_0,\; e=x_w-x_0,\; d=-(z_w-z_0)$.

$$\mathbf p_w=\mathbf R_{wc}\,\mathbf p_c+\mathbf t_{wc},\qquad
\begin{bmatrix}\mathbf p_w\\1\end{bmatrix}=
\begin{bmatrix}\mathbf R_{wc}&\mathbf t_{wc}\\\mathbf 0^\top&1\end{bmatrix}
\begin{bmatrix}\mathbf p_c\\1\end{bmatrix}$$

$\mathbf R_{wc}\in SO(3)$ rotates vectors from frame $c$ to frame $w$ ($\mathbf R^\top\mathbf R=\mathbf I$); $\mathbf t_{wc}$
is the origin of $c$ written in $w$; chains compose as $\mathbf T_{wb}\mathbf T_{bc}$. **Code:** the PX4 quaternion gives
$\mathbf R_{\text{local,body}}$ (`quat_to_matrix`); the downward camera sits at $(0,0,0.14)$ m in FRD, the depth camera
0.15 m above the base. Pose is **interpolated to the image timestamp** between 100 Hz odometry samples (a 10 ms error is
0.1 m at 10 m/s).

### B. UAV dynamics (background) and what PX4 does

Newton: $m\ddot{\mathbf p}=\mathbf F_{\mathrm{net}}$. In NED, with thrust $T=\sum k_f\omega_i^2$ along body $-z$:

$$m\ddot{\mathbf p}=m g\,\mathbf e_z-T\,\mathbf R\,\mathbf e_z$$

Hover is $T=mg$; tilting by $\theta$ at constant altitude gives $a_h=g\tan\theta$, so horizontal motion lags
(attitude must change first). *Illustrative, from the PX4 `x500_base` model:* $m\approx2.06$ kg, $k_f=8.549\times10^{-6}$,
$\omega_{\max}=1000$ rad/s → $T_{\max}=34.2$ N vs weight 20.2 N (thrust-to-weight 1.69). The *commanded* setpoint is
therefore never the *resulting* motion: PX4's cascaded loops (position → velocity → attitude → body rate → motors) and
the vehicle's lag sit between them. The project does not model rotor dynamics; its avoidance planner uses a *fitted*
first-order response model (§8 I).

### C. State estimation and odometry

The vehicle state $\mathbf x=[p_x,p_y,p_z,v_x,v_y,v_z]^\top$ (plus attitude and biases) is estimated by **PX4's EKF2**
from simulated IMU, barometer, magnetometer and GNSS; the project reads it (`vehicle_odometry`, 100 Hz) and does **not**
re-estimate it. An EKF alternates *predict* ($\hat{\mathbf x}^-=f(\hat{\mathbf x})$, $\mathbf P^-=\mathbf F\mathbf P\mathbf F^\top+\mathbf Q$)
and *correct* ($\mathbf K=\mathbf P^-\mathbf H^\top\mathbf S^{-1}$, $\mathbf S=\mathbf H\mathbf P^-\mathbf H^\top+\mathbf R$,
$\hat{\mathbf x}=\hat{\mathbf x}^-+\mathbf K\mathbf y$). Frames and timestamps matter because a pose used with the
wrong frame or time shifts every derived measurement. The project's own filters are the debris Kalman filter (§F) and the
survivor EKF (§D).

### D. Survivor detection and visual geometry

**Detection [Implemented].** HSV masks (clothing H 5–22, S ≥ 170; head H 8–28; legs H 100–128). For each clothing region:
$$\text{confidence}=0.30+0.35\,[\text{head}]+0.20\,[\text{shape}]+0.15\,[\text{legs}]$$
(≥ 0.55 strong, ≥ 0.30 weak); a candidate is published after ≥ 5 of the last 8 frames agree. False positives:
orange look-alikes (barrel, cone, tarp). **Localisation [Implemented]** uses **ray–plane intersection and an EKF — not
depth**. Pixel $(u,v)$ → body ray $\mathbf r_b\propto(-(v-c_y)/f_y,\,(u-c_x)/f_x,\,1)$, camera position
$\mathbf c=\mathbf p+\mathbf R(0,0,0.14)^\top$, then

$$\mathbf p=\mathbf c+s\,\mathbf r,\quad s=\frac{z_{\text{plane}}-c_z}{r_z},\qquad
h(\mathbf p)=\Big(c_x+f_x\tfrac{y_b}{z_b},\;c_y-f_y\tfrac{x_b}{z_b}\Big)$$

with $\mathbf b=\mathbf R^\top(\mathbf p-\mathbf c)$ and a $2\times3$ Jacobian. With a hovering vehicle the height
assumption ($0.9\pm0.6$ m) leaves an error $\Delta h\tan\theta$; when the vehicle moves the rays intersect (least-squares
triangulation) and the filter converges. *Not implemented:* depth-based localisation of survivors, semantic memory,
Grounding DINO.

### E. Uncertainty

State covariance $\operatorname{Cov}(\mathbf x)=\mathbb E[(\mathbf x-\hat{\mathbf x})(\mathbf x-\hat{\mathbf x})^\top]$.
Pixel noise $\sigma_{px}^2=\max(3,0.15b)^2+(f\sigma_{att})^2+(f\sigma_{pos}/\rho)^2$ with $\sigma_{att}=1.5^\circ$,
$\sigma_{pos}=0.15$ m, range $\rho$; reported covariance adds a 0.2 m systematic floor. The reported
**horizontal 1σ** is $\sqrt{\lambda_{\max}}$ of the horizontal $2\times2$ block. A 1σ is the filter's *belief* about its
error under assumed noise; the *measured error* is distance to simulator truth (offline). They agree when assumptions
hold (most Phase 8 final errors fell inside 2σ) and disagree under partial occlusion (an occluded duplicate was off by
2.2σ).

### F. Debris tracking

State $\mathbf x=[\mathbf p;\mathbf v]\in\mathbb R^6$ (local NED), gravity as a *known input*:

$$\mathbf x_{k+1}=\mathbf F\mathbf x_k+\mathbf B g,\quad
\mathbf F=\begin{bmatrix}\mathbf I&\Delta t\mathbf I\\\mathbf 0&\mathbf I\end{bmatrix},\quad
\mathbf B=\begin{bmatrix}\tfrac12\Delta t^2\mathbf e_z\\\Delta t\,\mathbf e_z\end{bmatrix},\; g=9.8$$

$\Delta t$ is the *sensor-timestamp* difference between frames (variable). Process noise
$\sigma_a=3$ m/s²; measurement $\sigma_m=0.10$ m (0.30 m if cut by the image border). **Association — implemented
exactly as the Mahalanobis form:**

$$d_M^2=\mathbf y^\top\mathbf S^{-1}\mathbf y,\quad \mathbf y=\mathbf z-\mathbf H\hat{\mathbf x}^-,\quad
\mathbf S=\mathbf H\mathbf P^-\mathbf H^\top+\mathbf R\;\le\;16.27\;(\chi^2_3,\,99.9\%)$$

plus a reach gate, then minimum-total-cost assignment by `scipy.optimize.linear_sum_assignment` (Hungarian).
*Illustrative:* residual $(0.12,-0.05,0.20)$ m with $\mathbf S=0.04\mathbf I$ gives $d_M^2=1.42$ → accepted. Without
gravity the vertical velocity is under-estimated by ≈ 1.1 m/s (measured).

### G. Trajectory prediction

**[Implemented]** ballistic constant-acceleration model, $\mathbf a=(0,0,9.8)$, horizons 0.1…2.0 s:
$$\mathbf p(t+h)=\mathbf p+\mathbf v\,h+\tfrac12\mathbf a\,h^2,\qquad \mathbf P(h)=\mathbf F(h)\mathbf P\mathbf F(h)^\top+\mathbf Q(h)$$
Constant-velocity and estimated-acceleration variants exist but are not default. The model has no drag/bounce/map, so
error grows with horizon: a velocity error $\delta v$ costs $\delta v\,h$, a wrong acceleration $\tfrac12\delta a\,h^2$
($4.9$ m at 1 s for constant velocity). Measured RMSE (ballistic): 0.056 m @ 0.5 s, 0.110 m @ 1 s, 0.414 m @ 2 s
(constant velocity 4.44 m @ 1 s). Only 41 of 2108 predictions at 2 s could be scored.

### H. Collision risk

With $\mathbf r(h)=\mathbf p_{deb}(t+h)-\mathbf p_{uav}(t+h)$ (UAV at constant velocity) the code samples the predicted path
every 0.01 s: $d_{\min}=\min_h\lVert\mathbf r(h)\rVert$, $t_{ca}=\arg\min$. The closed form for constant relative velocity

$$\tau^*=-\frac{\mathbf r\cdot\mathbf v_{rel}}{\mathbf v_{rel}\cdot\mathbf v_{rel}},\quad \tau^*\in[0,\text{horizon}]$$

is **computed and published for comparison only**; decisions use the sampled minimum (gravity makes $\mathbf v_{rel}$
non-constant). Radii: contact $=0.40+0.71\cdot\text{size}$, safety $=\text{contact}+0.30$ m (0.684 m / 0.984 m for a
0.4 m box). States: **CRITICAL** if $d_{\min}<$ contact, or $<$ safety with $t_{ca}\le0.75$ s; **WARNING**
$<$ safety later; **WATCH** if $d_{\min}-\min(\sigma_r,\,0.10+0.40t_{ca})<$ safety; else **SAFE**;
**POTENTIAL_THREAT** for unconfirmed fast tracks. Valid only inside the 2 s horizon and for a constant-velocity UAV.

### I. Obstacle avoidance

Risk results do not move the UAV directly: `debris_avoidance` scores 19 candidate setpoints (hold; 8 directions × 2.5/4 m;
climb 2 m; descend 1 m) by simulating a fitted response model

$$\mathbf v_{cmd}=\operatorname{clamp}(k_p(\mathbf p_{sp}-\mathbf p)),\;\;
\mathbf a_{cmd}=\operatorname{clamp}(k_v(\mathbf v_{cmd}-\mathbf v)),\;\;\dot{\mathbf a}=(\mathbf a_{cmd}-\mathbf a)/\tau$$

(horizontal $\tau=0.493$ s, $k_p=0.827$, $k_v=3.20$, $a_{\max}=11.1$ m/s²), rejects candidates violating altitude
[1.5, 12] m, speed (5 m/s horizontal), structure keep-out or required clearance, and picks the lowest
$J=10\,\text{risk}+1.0\,\text{deviation}+0.5\,\text{effort}+0.5\,\text{change}+0.5\,\text{altitude}$. The output is a
**proposal**; the controller validates and sends the final setpoint. **Late detection is dangerous** because of lag:
*illustratively*, a 4 m sidestep commanded from hover has moved the UAV 0.35 m at 0.5 s and 1.73 m at 1.0 s — the
measured minimum useful warning is ≈ 0.9 s; the chain also depends on depth frames (a 0.76 s gap lost one case; ≥ 750 ms
gaps collide).

### J. SLAM and navigation

*Odometry* = motion between times (PX4 EKF2); *localisation* = pose in a known map; *mapping* = building the map;
*SLAM* = both jointly (`slam_toolbox`, 2-D pose graph with scan matching and loop closure); *path planning* = A\* on the
inflated occupancy grid; *trajectory control* = position setpoints + PX4 loops. Verified scope: **2-D slice at 6 m,
720-ray lidar**, not 3-D. PX4 flies the vehicle; SLAM supplies the map and the vehicle's place in it (goals are
converted between map and PX4 frames through both pose estimates). **Simulator ground truth is not used online**, only by
offline scorers. Verified error: 0.08–0.57 m (village), 0.50–2.80 m (urban, worse than its own odometry input).

### K. Coverage-based search planning

Footprint half-extents $(\ell_f,\ell_r)=m\,h\big(\tfrac{H/2}{f_y},\tfrac{W/2}{f_x}\big)$ with $m=0.8$ and $h$ the height
above the target plane; lane spacing $=2\ell_\perp(1-\omega)$, $\omega=0.5$; coverage and path length

$$\text{coverage}=\frac{\#\text{cells seen}}{\#\text{cells in area}},\qquad L=\sum_k\lVert\mathbf w_{k+1}-\mathbf w_k\rVert$$

on a 0.5 m grid filled from the real pose and attitude. Coverage is *geometric* (walls that hide a cell are not
modelled), unreachable targets are skipped, and early return, time budgets (88 % at a 35 s budget) or the first-found
policy (48 %) end below 100 %. *Illustrative:* 12×8 m at 5 m → 3 lanes, 23.8 m.

### L. Control theory

The application is a **supervisory, set-point-based** controller: it sends *position* setpoints
(`OffboardControlMode.position=true`, 20 Hz) and closes the loop only logically (state transitions test PX4 feedback:
altitude within 0.25 m, waypoint within 0.5 m, arming/mode flags, telemetry age). **It does not implement PID.** The
speed cap is geometric: PX4 commands $v\approx\text{MPC\_XY\_P}\cdot e$ with $\text{MPC\_XY\_P}=0.95$, so the controller
keeps the setpoint within $v_{lim}/0.95$ of the vehicle (2 m/s → 2.1 m). Inside PX4 (background) the loops include
$u(t)=K_Pe(t)+K_I\!\int_0^te(\lambda)d\lambda+K_D\,de/dt$: $K_P$ reacts to present error, $K_I$ removes steady offset,
$K_D$ damps. Saturation (e.g. 12 m/s limit, 11 m/s² fitted acceleration), the 0.49 s lag and the sample rates are why
a command is not the motion. Measured PX4 behaviour in hover: altitude RMSE 0.070–0.096 m (5 flights).

### M. Safety logic and state machine

```mermaid
stateDiagram-v2
  [*] --> WAIT_FOR_DATA
  WAIT_FOR_DATA --> PRESTREAM: telemetry fresh (+START if managed)
  PRESTREAM --> REQUEST_OFFBOARD: 1.5 s setpoint stream
  REQUEST_OFFBOARD --> WAIT_PREFLIGHT: PX4 in Offboard
  WAIT_PREFLIGHT --> REQUEST_ARM: preflight checks pass
  REQUEST_ARM --> TAKEOFF: armed
  TAKEOFF --> SEARCH: altitude reached (search mission)
  TAKEOFF --> HOLD: altitude reached (hover mode)
  TAKEOFF --> WAYPOINT_1: altitude reached (waypoint mode)
  WAYPOINT_1 --> WAYPOINT_2
  WAYPOINT_2 --> RETURN_HOME
  SEARCH --> RETURN_HOME: complete, RETURN_HOME, no goal 5 s, budget
  HOLD --> REQUEST_LAND: 30 s hold
  RETURN_HOME --> REQUEST_LAND: home reached
  REQUEST_LAND --> LANDING: NAV_LAND accepted
  LANDING --> COMPLETE: landed and disarmed
  TAKEOFF --> FAILSAFE: any monitored state
  SEARCH --> FAILSAFE: impact, jump, envelope, stale telemetry
  FAILSAFE --> [*]: PX4 AUTO LAND
  COMPLETE --> [*]
```

Checks (`flight_safety.py`, above 0.5 m): acceleration > 30 m/s² (impact); position jump > $0.5+\tfrac12 30\,\Delta t^2$ m;
velocity jump > $3+30\Delta t$ m/s; speed > 6.5 m/s horizontal or 3 m/s vertical; estimator reset; altitude excursion
> 1 m in cruise. Telemetry older than the limit (position 1.0 s; status 1.0 s, **3.0 s in urban runs** because PX4
publishes status at ≈ 2 Hz of *simulation* time) → FAILSAFE → PX4 `NAV_LAND`. **Why a fallback:** every upstream layer
can be stale or wrong; this one needs no perception. Mission-level fallbacks (manager): perception lost 3 s,
localisation lost, debris protection lost → RETURN_HOME; in SLAM worlds the return is *routed on the map* (breadcrumb
retrace if no route) because a climb-first return hit slabs twice.

### N. Evaluation metrics

| Group | Metric | Formula / definition |
|---|---|---|
| Detector | precision, recall, F1 | $P=\tfrac{TP}{TP+FP}$, $R=\tfrac{TP}{TP+FN}$, $F_1=\tfrac{2PR}{P+R}$ |
| Localisation | horizontal error | $\lVert\hat{\mathbf p}_{ne}-\mathbf p^{true}_{ne}\rVert$, offline vs truth |
| Tracking / prediction | RMSE | $\sqrt{\operatorname{mean}(e^2)}$ to the true box **surface** |
| Mission | completion, coverage, search time, `objective_met` | from `mission_report.json` |
| Safety | box collision; closest box; manoeuvres; failsafes | collision = box surface ≤ 0.40 m from vehicle centre (near miss ≤ 0.70 m) |

With 12/12 successes the one-sided 95 % lower bound on completion is $0.05^{1/12}\approx0.78$.

---

## 9. ROS 2 topics and interfaces

A **node** is a process; a **topic** a named typed stream; a **message** its type; services and actions exist in ROS 2
but this project defines **none** — every interface is a topic. PX4's internal bus is **uORB**; the XRCE agent mirrors
chosen uORB topics as `/fmu/*`. Full tables: [docs/ros2_topics.md](docs/ros2_topics.md).

| Topic | Publisher | Subscriber | Type | Purpose |
|---|---|---|---|---|
| `/fmu/in/offboard_control_mode`, `/fmu/in/trajectory_setpoint`, `/fmu/in/vehicle_command` | `flight_controller` | PX4 | `px4_msgs/OffboardControlMode`, `TrajectorySetpoint`, `VehicleCommand` | the **only** PX4 command path |
| `/fmu/out/vehicle_odometry` | PX4 | detector, risk, avoidance, localiser, planner, navigator, `slam_bridge` | `px4_msgs/VehicleOdometry` | pose/attitude 100 Hz |
| `/fmu/out/vehicle_local_position_v1`, `vehicle_status_v4`, `vehicle_land_detected` | PX4 | `flight_controller` (+ risk/avoidance/manager for position) | `px4_msgs/*` | state, arming, landed |
| `/camera/image_raw`, `/camera/camera_info` | Gazebo bridge | survivor perception, localiser | `sensor_msgs/Image`, `CameraInfo` | downward RGB |
| `/depth_up/image_raw`, `/depth_up/camera_info` | Gazebo bridge | debris detector | `sensor_msgs/Image` (32FC1), `CameraInfo` | upward depth |
| `/perception/survivor/detections` | `survivor_perception` | localiser, manager | `uav_interfaces/SurvivorDetectionArray` | candidates, semantic state |
| `/perception/survivor/locations` | `survivor_localization` | planner, manager | `uav_interfaces/SurvivorLocationArray` | 3-D position, covariance |
| `/perception/debris/tracks` → `predictions` → `risk` | tracker → predictor → risk | next stage; avoidance | `uav_interfaces/Debris*Array` | debris chain |
| `/perception/debris/avoidance_command` | `debris_avoidance` | `flight_controller`, manager | `uav_interfaces/AvoidanceCommand` | proposal |
| `/planning/search/goal_raw` → `/planning/search/goal` | planner → navigator | navigator → controller | `uav_interfaces/SearchGoal` | coverage goal (navigator routes it) |
| `/map`, `/pose`, TF `map→odom`, `/uav/scan` | `slam_toolbox`, `slam_bridge` | `navigator` | `nav_msgs/OccupancyGrid`, … | SLAM |
| `/mission/command`, `/mission/status`, `/mission/report` | `mission_manager` | controller, navigator, operator | `uav_interfaces/MissionCommand`, `MissionStatus`, `std_msgs/String` | START/RETURN, report |
| `/uav/flight_status` | `flight_controller` | planner, manager, navigator, risk, avoidance | `uav_interfaces/FlightStatus` | controller state |

---

## 10. Installation and beginner setup guide

Verified against `scripts/` and `results/final/REPRODUCTION.md` on Ubuntu 24.04.4 with ROS 2 Jazzy, Gazebo Sim 8.11.0,
PX4 commit `d983b64`, px4_msgs `f719702`, Python 3.12. Nothing below was executed on a fresh machine for this report;
the build step was not re-run (the existing `install/` was used for the test run).

**Layout expected by the scripts** (they use `../PX4-Autopilot` relative to `ros2_ws`):

```
~/Desktop/drones/
├── PX4-Autopilot/     # PX4 source, built for SITL
└── ros2_ws/           # this repository
```

> **Maintainers:** the Git history on GitHub does not yet contain several directories used here (see
> [README_AUDIT.md](README_AUDIT.md)); commit them before cloning on another machine.

**1. System packages.**

```bash
sudo apt update
sudo apt install ros-jazzy-desktop ros-jazzy-ros-gz-bridge ros-jazzy-slam-toolbox ros-jazzy-vision-msgs ros-jazzy-cv-bridge ros-jazzy-rviz2 python3-colcon-common-extensions python3-pip
pip install --user numpy scipy opencv-python pymavlink pyulog matplotlib
```

(Gazebo Sim `gz` comes with the ROS Jazzy vendor packages here: `/opt/ros/jazzy/opt/gz_tools_vendor/bin/gz`.)

**2. PX4 (SITL).** Follow the [official Ubuntu setup](https://docs.px4.io/main/en/dev_setup/dev_env_linux_ubuntu.html)
(`Tools/setup/ubuntu.sh`), then:

```bash
cd ~/Desktop/drones/PX4-Autopilot && make px4_sitl_default
```

**3. Micro XRCE-DDS Agent** — build from [eProsima](https://github.com/eProsima/Micro-XRCE-DDS-Agent) so that
`/usr/local/bin/MicroXRCEAgent` exists (`MicroXRCEAgent udp4 -p 8888`).

**4. Build the workspace.**

```bash
cd ~/Desktop/drones/ros2_ws && source /opt/ros/jazzy/setup.bash && colcon build --symlink-install
source install/setup.bash
```

**5. Optional VLM / LLM** (needs the NVIDIA GPU for useful speed; the project installed Ollama in `~/ollama`):

```bash
OLLAMA_HOST=127.0.0.1:11434 OLLAMA_KEEP_ALIVE=60m ~/ollama/bin/ollama serve
~/ollama/bin/ollama pull gemma3:4b
```

Check the GPU first — on this machine only kernel `7.0.0-30` loads the NVIDIA module:

```bash
uname -r && nvidia-smi
```

**6. Run a first flight (hover) — one command starts Gazebo, PX4, the agent, the GCS heartbeat and the controller:**

```bash
cd ~/Desktop/drones/ros2_ws && source /opt/ros/jazzy/setup.bash && source install/setup.bash
scripts/run_flight_trial.sh results/my_first_run hover
```

Exit code 0 means every PX4-log check in `results/my_first_run/verification.json` passed. Add `HEADLESS=0` to see the
Gazebo window; `NVIDIA_OFFLOAD=1` renders on the NVIDIA GPU.

**7. Run the full mission from a sentence (small world, rules interpreter, no VLM needed):**

```bash
cd ~/Desktop/drones/ros2_ws && source /opt/ros/jazzy/setup.bash && source install/setup.bash
python3 scripts/survivor/make_worlds.py
INTERPRETER=rules HEADLESS=0 LIGHT=1 scripts/mission/run_instruction.sh "Search the whole site for survivors and avoid falling debris." multi demo_site
```

It asks you to confirm the read-back. Output: `results/phase11/live/<run>/mission_report.json`. For the urban world with
RViz (≈ 6 min, Intel graphics ≈ real-time factor 0.5):

```bash
cd ~/Desktop/drones/ros2_ws && source /opt/ros/jazzy/setup.bash && source install/setup.bash
scripts/disaster/run_demo.sh
```

**8. Telemetry in QGroundControl** (optional, not used in the recorded runs): install
[QGroundControl](https://docs.qgroundcontrol.com/) and start it while the simulation runs; PX4 SITL sends MAVLink on
UDP 14550. The project's heartbeat script already provides the ground-station link PX4 needs to arm.

**9. Tests.**

```bash
cd ~/Desktop/drones/ros2_ws && source /opt/ros/jazzy/setup.bash && source install/setup.bash
cd src/uav_autonomy && python3 -m pytest test -q
```

Expected (run during this audit): `552 passed, 6 skipped, 2 failed` — the two failures are the flake8/pep257 style-lint tests.

**Where outputs go.** Per run: `mission_report.json`, `verification.json` (PX4-log checks), node logs, `flight.ulg`.
Scoring scripts: `scripts/mission/evaluate_mission.py`, `scripts/survivor/evaluate_localization.py`,
`scripts/slam/evaluate_slam.py`.

**Common failures.**

| Symptom | Cause / fix |
|---|---|
| `ModuleNotFoundError: uav_interfaces` | workspace not sourced: `source install/setup.bash` |
| `gz: command not found` | `source /opt/ros/jazzy/setup.bash` first |
| PX4 will not arm | no ground-station link; run through the scripts (they start `gcs_heartbeat.py`) |
| PX4 waits forever at start | `PX4_GZ_WORLD` must match the world name (handled by the scripts) |
| FAILSAFE "telemetry became stale" on a slow machine | real-time factor ≈ 0.5: PX4 status arrives ≈ 1 s apart; the urban scripts pass `status_timeout_s:=3.0` |
| `nvidia-smi` fails / VLM unavailable | booted kernel without the NVIDIA module (`7.0.0-34`); boot `7.0.0-30` |
| Simulation starves | a CPU LLM/VLM or a second simulator is running; never run MuJoCo and Gazebo together |
| Leftover processes break a run | the trial script kills stale `px4`, `gz`, agent and node processes; re-run |

---

## 11. Results and evaluation

**All simulation.** Details and provenance (raw evidence on disk vs quoted from project documents) are in
[docs/evaluation_results.md](docs/evaluation_results.md). Failures are kept, not averaged away.

| Scenario | Evidence | Outcome |
|---|---|---|
| Unit tests | run during audit | 552 passed, 6 skipped, 2 style-lint failures |
| Integrated repeats, small world, no VLM (12 flights) | `results/phase13/` | 12/12 complete, landed, 0 failsafes; survivors 20/20; error median 0.085 m (site), max 0.75 m; boxes 36 released, **0 collisions**, closest 0.75 m |
| Same with live VLM (7 + 1 flights) | `results/phase16/` | 9 instances confirmed (0.02–0.20 m), **0 non-survivors confirmed**, 14 distractors rejected; first-found policy stopped at 48 % coverage; GUI flight: one box passed 0.50 m from the centre |
| Fault injection (8 types) | `results/phase14/` | all landed; 3 gaps found and fixed; **1 open** (no report if the manager dies) |
| Village (17 flights) | `results/village/` | 15 complete, 1 FAILSAFE, 1 REFUSED; SLAM RMSE 0.08–0.57 m; live-VLM flights: 0 false confirmations |
| Urban exterior batch | `results/disaster_gazebo/summary_ext.json` | 10/10 complete and landed; survivor entry error median 0.205 m, max 1.07 m; headline mission found 1 of 2 survivors; SLAM RMSE 0.5–2.8 m |
| **All 37 urban flights with a report** | `summary_missions.json` | **26 complete, 11 FAILSAFE** (8 stale-status before the timeout parameter, 2 impacts in a climb-first return, 1 contaminated by a concurrent job) |
| Debris chain and perception, Phases 0–7 | quoted from `results/final/MASTER_RESULTS.md` (raw runs absent) | detection 86/86, 0 ID switches, prediction RMSE 0.11 m @ 1 s, risk 10/10 collisions CRITICAL, avoidance runs-with-collision 11/14 → 5/14, VLM: 0 of 100 non-survivor crops confirmed, 24 of 45 clear-survivor crops confirmed (held-out) |
| Instruction interpretation | `results/phase11/` | 0 unsafe acceptances; 24/30 (rules), 23/30 (model) held-out correct |
| MuJoCo (separate sim) | project docs | 6/6 missions, 12 tests; **ground-truth state, no VLM, SLAM, debris avoidance or failsafes** — not comparable |

**Limitations of this evidence.** Twelve repeats is small (95 % lower bound ≈ 78 %); only two manikin placements and one
manikin appearance; boxes in the repeat missions were released above the moving vehicle at release time, so
"0 of 36 collisions" is weaker than the hover tests; operator confirmation was automatic in scripted runs; the VLM
rejects individual true-survivor crops (a survivor counts as confirmed if any crop was); `results/faculty_vlm/` urban
VLM attempts logged a "confirm" but no report carries `SURVIVOR_CONFIRMED`, and 6 of 12 such flights ended in FAILSAFE
(cause not investigated here).

---

## 12. Figures and visualisations

| | |
|---|---|
| ![Simulation site](results/disaster_gazebo/screenshots/urban_C/top_down_site.png) | ![Downward camera view](results/final/figures/01_downward_camera_collapsed_building.jpg) |
| *Urban disaster zone, top-down render (Gazebo, procedural meshes).* | *Downward RGB camera view of the survivor in the small collapsed-building world (the UAV's shadow is visible).* |
| ![Survivor confirmed](results/final/figures/15_survivor_confirmed_by_vlm.jpg) | ![Debris detection](results/final/figures/05_debris_detection_debug_view.jpg) |
| *Candidate confirmed by the VLM (confidence 0.95, "cartoon figure"); live node overlay.* | *Depth-based detection of a single falling box: range 9.0 m, size 0.47 m, confidence 0.94.* |

![Trajectory prediction](results/final/figures/06_trajectory_prediction_view.png)
*Predictor output for one falling track (ballistic prediction vs later tracked positions).*

![Prediction error vs horizon](results/final/figures/07_prediction_error_vs_horizon.png)
*RMSE vs prediction horizon for three motion models (log scale).*

![Collision-risk traces](results/final/figures/08_collision_risk_traces.png)
*Risk state vs time for four cases: safe pass, near miss, direct hit, lateral hit (only partly seen → POTENTIAL_THREAT).*

![Avoidance, direct threats](results/final/figures/09_avoidance_direct_threats.png)
*Avoidance of three direct hits on a hovering UAV: selected candidate, feasibility, and true separation (min 1.66 m).*

![Avoidance failure: lateral throw](results/final/figures/12_avoidance_failure_lateral_throw.png)
*A recorded failure case (lateral throw with under one second of flight).*

![SLAM map vs truth](results/faculty/slam_map_vs_truth.png)
*Urban faculty run: `slam_toolbox` map, SLAM trajectory and true wall outline at 6 m (offline truth); SLAM RMSE 1.33 m.*

The repository contains **no GIFs or videos** (docs that cite `results/demo/*.mp4` refer to files that are absent). More
figures: `results/final/figures/` (20 files) and `results/disaster_gazebo/screenshots/`.

---

## 13. Repository guide

| Path | Purpose |
|---|---|
| `src/uav_autonomy/uav_autonomy/` | all nodes and ROS-free logic modules (§7); `flight_controller.py` is the only PX4 commander |
| `src/uav_autonomy/test/` | unit tests (552 pass) |
| `src/uav_autonomy/{worlds,models,models_slam,models_disaster,config}/` | Gazebo worlds (small, village, urban), UAV models, bridge/SLAM/RViz configs |
| `src/uav_interfaces/` | custom messages |
| `src/px4_msgs/` | PX4 message definitions |
| `scripts/run_flight_trial.sh` | one-command flight; starts everything and verifies the PX4 log |
| `scripts/mission/`, `scripts/disaster/`, `scripts/village/`, `scripts/search/`, `scripts/survivor/`, `scripts/avoidance/`, `scripts/slam/` | scenario runners, batches, scorers (**scorers are the only code that reads ground truth**) |
| `missions/` | place catalogues and mission JSON files |
| `docs/` | per-phase design documents, this report's supporting docs, [README_original_concept.md](docs/README_original_concept.md), `figures/architecture.*` |
| `results/` | evidence per phase (many raw files are git-ignored); `results/final/` is a Phases 0–7 package dated 2026-10-06 (**outdated status text**; its figures are current) |
| `simulation/mujoco/` | separate MuJoCo simulation (not the same architecture) |
| `../PX4-Autopilot/` | unmodified PX4 source (sibling directory, separate repository) |

---

## 14. Limitations and future work

**Current limitations (supported by the audit).**

* *Validation:* simulation only; noise-free depth/camera; GNSS available; no wind; one vehicle; small sample sizes.
* *Perception:* the survivor detector knows only one orange manikin; look-alikes pass without the VLM; the VLM rejects
  straight-down views and some true crops; the urban-world VLM was not demonstrated in reports.
* *Mapping/navigation:* SLAM is 2-D at one altitude; error is 0.5–2.8 m in the urban world and larger than PX4's own
  estimate; interiors are out of scope.
* *Avoidance:* ≈ 0.9 s warning needed; hard-acceleration transit, short lateral throws and the roof-opening interior
  fail; the planner is not map-aware.
* *Faults:* no report if the mission manager dies; two simultaneous faults and wrong-but-live data are untested;
  the operator read-back is the only guard against a dropped second task.
* *Portability:* the NVIDIA GPU is needed for a live VLM and only loads on one kernel; the stack assumes the
  `../PX4-Autopilot` sibling layout and a specific PX4/px4_msgs pair; MuJoCo lacks VLM, SLAM, avoidance and failsafes.
* *Software quality:* 2 style-lint tests fail (281 flake8 findings); older nodes (`rescue_mission.py`, `vlm_*` files)
  remain unreferenced; GitHub history lags the working tree.

**Proposed future work (not implemented).** Real-hardware flight; GPS-denied estimation (VIO/ORB-SLAM3-style) and 3-D
mapping; a learned person detector and larger survivor dataset; VLM-based reasoning on oblique views; map-aware
avoidance; multi-area missions and resume after early return; mission-manager redundancy; sensor noise and wind models;
reconciling MuJoCo with the Gazebo stack.

---

## 15. Conclusion

The project delivers a modular, safety-gated UAV rescue pipeline in simulation: a validated mission from a sentence, a
coverage search with side-view inspection, 3-D survivor localisation with uncertainty (typically 0.1–0.2 m in the
small world), an optional VLM confirmation that produced no false confirmations in the live-VLM missions, a
detect-track-predict-assess-avoid chain for falling debris with a measured 0.9 s envelope, 2-D SLAM and A\* routing in
larger worlds, and a single flight controller that validates all proposals and falls back to PX4's landing on any
safety violation. Evidence includes 552 passing tests, 12/12 repeated integrated missions, 8 fault types that all
landed, and a kept record of failures (11 of 37 urban flights, one failsafe in the search-planner batch, one village
failsafe). It does **not** show GPS-denied flight, real-world robustness or a general survivor detector; those are the
honest next steps.

---

## 16. References and study material

**Base paper.** X. Wang\*, D. Yang\*, Z. Wang\*, H. Kwan, W. Wu, H. Li, Y. Liao, S. Liu, "Towards Realistic UAV
Vision-Language Navigation: Platform, Benchmark, and Methodology," *ICLR 2025*.
[arXiv:2410.07087](https://arxiv.org/abs/2410.07087) · [ICLR page](https://iclr.cc/virtual/2025/poster/28193) ·
[project page](https://prince687028.github.io/Travel).

**Software documentation.** [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/index.html) ·
[PX4 ROS 2 user guide](https://docs.px4.io/main/en/ros2/user_guide.html) ·
[PX4 Offboard mode](https://docs.px4.io/main/en/flight_modes/offboard.html) ·
[PX4 uORB](https://docs.px4.io/main/en/middleware/uorb.html) ·
[PX4 control architecture](https://docs.px4.io/main/en/flight_stack/controller_diagrams.html) ·
[PX4 EKF2](https://docs.px4.io/main/en/advanced_config/tuning_the_ecl_ekf.html) ·
[PX4 Gazebo simulation](https://docs.px4.io/main/en/sim_gazebo_gz/) ·
[Gazebo Harmonic](https://gazebosim.org/docs/harmonic/getstarted/) ·
[Micro XRCE-DDS](https://micro-xrce-dds.docs.eprosima.com/en/latest/) ·
[QGroundControl](https://docs.qgroundcontrol.com/) · [Ollama Gemma 3](https://ollama.com/library/gemma3).

**Papers and books** (bibliographic data checked against Crossref/arXiv).

1. R. E. Kálmán, "A New Approach to Linear Filtering and Prediction Problems," *J. Basic Engineering* 82(1):35–45, 1960 (Kalman filter).
2. H. W. Kuhn, "The Hungarian method for the assignment problem," *Naval Research Logistics Quarterly* 2(1–2):83–97, 1955 (data association).
3. P. E. Hart, N. J. Nilsson, B. Raphael, "A Formal Basis for the Heuristic Determination of Minimum Cost Paths," *IEEE Trans. Systems Science and Cybernetics* 4(2):100–107, 1968 (A\*).
4. S. Macenski, I. Jambrecic, "SLAM Toolbox: SLAM for the dynamic world," *J. Open Source Software* 6(61):2783, 2021, [doi:10.21105/joss.02783](https://joss.theoj.org/papers/10.21105/joss.02783).
5. L. Meier, D. Honegger, M. Pollefeys, "PX4: A node-based multithreaded open source robotics framework for deeply embedded platforms," *ICRA 2015*, 6235–6240.
6. D. Mellinger, V. Kumar, "Minimum snap trajectory generation and control for quadrotors," *ICRA 2011*, 2520–2525 (multirotor dynamics).
7. P. Fiorini, Z. Shiller, "Motion Planning in Dynamic Environments Using Velocity Obstacles," *Int. J. Robotics Research* 17(7):760–772, 1998 (collision avoidance background).
8. H. Choset, "Coverage for robotics – A survey of recent results," *Annals of Mathematics and Artificial Intelligence* 31:113–126, 2001.
9. Gemma Team, "Gemma 3 Technical Report," [arXiv:2503.19786](https://arxiv.org/abs/2503.19786), 2025.
10. R. Hartley, A. Zisserman, *Multiple View Geometry in Computer Vision*, 2nd ed., Cambridge University Press, 2004 (camera model, triangulation).
11. S. Thrun, W. Burgard, D. Fox, *Probabilistic Robotics*, MIT Press, 2005 (EKF, SLAM, occupancy grids).

**Project study material.** [docs/PROJECT_EXPLAINED_FOR_GPT.md](docs/PROJECT_EXPLAINED_FOR_GPT.md),
[docs/PROJECT_EXPLAINED.docx](docs/PROJECT_EXPLAINED.docx), per-phase documents in [docs/](docs/), the Phases 0–7
package in [results/final/](results/final/README.md), and (outside this repository, in the project root)
`UAV_DISASTER_RESCUE_COMPLETE_STUDY_GUIDE.md` and `PROJECT_CONTEXT.md`.

---

## 17. Glossary

| Term | Meaning |
|---|---|
| UAV | unmanned aerial vehicle; here a simulated quadrotor (PX4 X500) |
| PX4 | open-source autopilot firmware: stabilisation, estimation, failsafes |
| SITL | software-in-the-loop: the real PX4 code running on a PC against a simulator |
| ROS 2 | robotics middleware: nodes exchange messages on topics |
| uORB | PX4's internal publish/subscribe message bus |
| DDS / XRCE-DDS | data-distribution middleware; the Micro XRCE-DDS agent bridges uORB and ROS 2 |
| Offboard mode | PX4 mode in which an external program streams setpoints |
| Setpoint | a target (here a position) the controller should reach |
| Odometry | estimate of motion/pose over time |
| EKF | extended Kalman filter: recursive estimator for nonlinear systems |
| Covariance | matrix of estimate uncertainty; its square roots are standard deviations (σ) |
| Mahalanobis distance | residual size measured in units of its uncertainty, $\sqrt{\mathbf y^\top\mathbf S^{-1}\mathbf y}$ |
| SLAM | simultaneous localisation and mapping |
| Occupancy grid | map of cells marked free / occupied / unknown |
| A\* | graph search that finds a least-cost path |
| VLM | vision-language model: answers questions about images (here `gemma3:4b` via Ollama) |
| Collision risk | here: predicted minimum separation vs contact/safety radii, with a state (SAFE…CRITICAL) |
| Failsafe | a fallback that needs no perception: here FAILSAFE → PX4 `NAV_LAND` |
| Real-time factor | simulated seconds per wall-clock second |

---

## 18. A beginner's learning path

1. **Understand the architecture:** §6 and the diagram; then [docs/PROJECT_EXPLAINED_FOR_GPT.md](docs/PROJECT_EXPLAINED_FOR_GPT.md).
2. **Run the simulation:** §10 steps 6–7 (hover, then a mission with `INTERPRETER=rules`).
3. **Inspect topics and odometry:** `ros2 topic list`, `ros2 topic hz /fmu/out/vehicle_odometry`, `ros2 topic echo /uav/flight_status --field state` ([ros2_topics](docs/ros2_topics.md)).
4. **Follow a mission through the code:** `mission_language.py` → `mission_logic.py` → `flight_controller.py` (`control_loop`) → `search_planning.py`.
5. **Study perception and localisation:** `survivor_detection.py`, `survivor_confirmation.py`, `survivor_localization.py` with [§8 D–E](#d-survivor-detection-and-visual-geometry) and the worked numbers in the math document.
6. **Study debris prediction and avoidance:** `debris_tracking.py` → `debris_prediction.py` → `debris_risk.py` → `debris_avoidance.py`; [§8 F–I](#f-debris-tracking).
7. **Study control and safety:** `flight_safety.py`, `avoidance_interface.py`; [§8 L–M](#l-control-theory).
8. **Reproduce the evaluation:** run the unit tests, then `scripts/mission/run_phase13_14.sh all` (≈ 70 min) and the scorers in `scripts/`; compare with [docs/evaluation_results.md](docs/evaluation_results.md).
