```{=html}
<p align="center">
```
`<img src="amrita.png" alt="Amrita Vishwa Vidyapeetham" width="300">`{=html}
```{=html}
</p>
```
```{=html}
<h1 align="center">
```
Vision-Language UAV Disaster-Rescue System
```{=html}
</h1>
```
```{=html}
<p align="center">
```
`<b>`{=html}Natural-language mission planning · Survivor detection and
localisation · Falling-debris avoidance · Autonomous return and
landing`</b>`{=html}`<br>`{=html} ROS 2 Jazzy · PX4 Autopilot · Gazebo
Harmonic · Python · OpenCV · Local vision-language model
```{=html}
</p>
```
> **Project scope:** This repository describes a simulation-based
> research project. It is not evidence of flight on a real UAV.
> Capabilities and results below are reported from the project material
> supplied for this README and should be checked against the current
> repository before formal submission.

## Contents

1.  [Project details](#1-project-details)
2.  [Abstract](#2-abstract)
3.  [Introduction and problem
    statement](#3-introduction-and-problem-statement)
4.  [Toy example](#4-toy-example-from-instruction-to-landing)
5.  [System architecture](#5-system-architecture)
6.  [Methodology and control logic](#6-methodology-and-control-logic)
7.  [Mathematics and physics](#7-mathematics-and-physics)
8.  [ROS 2, PX4, and Gazebo](#8-ros-2-px4-and-gazebo)
9.  [Setup and running](#9-setup-and-running)
10. [Results](#10-results)
11. [Limitations and future work](#11-limitations-and-future-work)
12. [Repository guide](#12-repository-guide)
13. [Conclusion](#13-conclusion)
14. [References](#14-references)
15. [Glossary and beginner learning
    path](#15-glossary-and-beginner-learning-path)

------------------------------------------------------------------------

## 1. Project details

  -------------------------------------------------------------------------------------------------------------------------------
  Item                                Details
  ----------------------------------- -------------------------------------------------------------------------------------------
  **Project title**                   Vision-Language UAV Navigation: Autonomous UAV Disaster-Rescue System

  Institution                         Amrita Vishwa Vidyapeetham

  Repository                          [Drones: Vision-Language UAV
                                      Navigation](https://github.com/sandhiyaa031/Drones_S5_CD9_Vision_Language_UAV_Navigation)

  Base paper                          Wang et al., *Towards Realistic UAV Vision-Language Navigation: Platform, Benchmark, and
                                      Methodology*, ICLR 2025, [arXiv:2410.07087](https://arxiv.org/abs/2410.07087)

  Faculty guide                       **To be confirmed by the team**

  Department / campus / academic year **To be completed by the team**
  -------------------------------------------------------------------------------------------------------------------------------

### Team members

The details below were present in the supplied project README. **Verify
every name, roll number, and email before submitting the report.**

  -----------------------------------------------------------------------------------------
  Name                    Roll number             Email
  ----------------------- ----------------------- -----------------------------------------
  Jenishaa Bharathi M     CB.SC.U4AIE24221        cb.sc.u4aie24221@cb.students.amrita.edu

  Naveen K                CB.SC.U4AIE24235        cb.sc.u4aie24235@cb.students.amrita.edu

  Pooja N                 CB.SC.U4AIE24242        cb.sc.u4aie24242@cb.students.amrita.edu

  Pranesh M               CB.SC.U4AIE24345        cb.sc.u4aie24345@cb.students.amrita.edu

  Sandhiya D              CB.SC.U4AIE24353        cb.sc.u4aie24353@cb.students.amrita.edu
  -----------------------------------------------------------------------------------------

## 2. Abstract

After an earthquake or structural collapse, a small unmanned aerial
vehicle (UAV) can search dangerous outdoor areas while keeping human
responders away from unstable rubble. The challenge is not merely to
fly: the UAV must interpret a mission, cover a search region, recognise
possible survivors, estimate their positions, react to moving debris,
and return safely.

This project develops a modular autonomy pipeline using ROS 2, PX4
Autopilot, and Gazebo simulation. A natural-language instruction is
converted into a bounded mission description. A mission manager checks
whether the required components are available before starting. A
coverage planner generates search waypoints; computer vision proposes
survivor candidates; an optional local vision-language model (VLM) can
confirm or reject candidates; and a localisation module estimates
candidate positions and uncertainty. A separate debris pipeline detects
objects in depth images, tracks their motion, predicts future positions,
estimates collision risk, and proposes evasive setpoints. A single
flight-controller node validates navigation and avoidance proposals
before sending position setpoints to PX4.

The application does **not** replace PX4's low-level stabilisation
controller. It provides supervisory autonomy, while PX4 estimates
vehicle state and controls the vehicle's attitude and motors. The
project has also explored 2-D SLAM-based mapping and route planning in
larger simulated environments.

The reported evidence includes repeated simulated missions, unit tests,
debris-avoidance trials, fault-injection tests, and VLM evaluations.
These results are simulation-only and have important limitations,
including a detector tuned to a simulated manikin, finite avoidance
reaction time, and weaker mapping accuracy in some urban scenarios.

## 3. Introduction and problem statement

### 3.1 Motivation

Disaster sites contain unstable structures, narrow passages, poor
visibility, and falling debris. Sending responders into every area
immediately can be dangerous. A UAV can provide an initial aerial search
and report likely survivor locations.

Three problems must be solved together:

1.  **Perception:** identify likely survivors and detect moving debris
    from onboard sensors.
2.  **Navigation and control:** search the environment, avoid hazards,
    and follow safe routes.
3.  **Mission-level reasoning:** turn an operator's instruction into a
    bounded task, monitor progress, and decide when to return or land.

A detector alone does not make a rescue system. Its output must be
localised, checked for uncertainty, used by a planner, and delivered
through a controlled flight interface.

### 3.2 Problem statement

**Input:** a natural-language instruction and a simulated disaster
environment.

**Desired outputs:** - a validated mission plan; - autonomous take-off
and area search; - survivor candidates with estimated 3-D positions and
uncertainty; - detection and avoidance of falling debris within the
tested operating envelope; - mission-status and evaluation reports; -
safe return and landing.

**Assumptions:** one simulated quadrotor, predefined search areas,
simulated sensors, and a PX4 software-in-the-loop (SITL) flight stack.
The demonstrated setup is not a real-world rescue deployment.

### 3.3 Main objectives

-   Convert a human instruction into a constrained mission description.
-   Search a region using planned waypoints.
-   Detect and localise possible survivors.
-   Track falling objects and estimate collision risk.
-   Keep flight commands under one safety-checking controller.
-   Report success, failures, and limitations using reproducible
    simulation evidence.

## 4. Toy example: from instruction to landing

Consider the instruction:

> "Search the collapsed building for survivors and avoid falling
> debris."

The following numbers are **illustrative**, not measured experimental
results.

  -----------------------------------------------------------------------
  Step                    What the system does    Why it matters
  ----------------------- ----------------------- -----------------------
  1\. Interpret           Convert the sentence    Free text must become
                          into a mission with a   explicit, bounded
                          named search area,      parameters.
                          altitude, time budget,  
                          and debris-protection   
                          requirement.            

  2\. Validate            Check the area,         An ambiguous or
                          altitude, budget, and   incomplete mission must
                          required nodes. Refuse  not automatically arm
                          take-off if required    the UAV.
                          checks fail.            

  3\. Take off            The flight controller   PX4 requires a valid
                          streams setpoints,      external setpoint
                          requests PX4 Offboard   stream before Offboard
                          mode, arms, and climbs  flight.
                          to the target altitude. 

  4\. Search              A coverage planner      Overlap reduces gaps
                          generates overlapping   between camera
                          lanes and inspection    observations.
                          waypoints.              

  5\. Detect              Camera images produce   One frame may contain a
                          possible-survivor       false positive.
                          candidates. Multiple    
                          frames help suppress    
                          transient detections.   

  6\. Confirm             If enabled and          Detection and semantic
                          available, the VLM      confirmation are
                          assesses a candidate    separate decisions.
                          crop.                   

  7\. Localise            Camera geometry and     A pixel location alone
                          vehicle pose estimate   is not a world
                          the candidate's         location.
                          position; uncertainty   
                          is reported.            

  8\. Assess debris       A detected box is       Current distance alone
                          associated with a       cannot tell whether an
                          track, its motion is    object will intersect
                          estimated, and future   the UAV's path.
                          separation is           
                          evaluated.              

  9\. Avoid               The avoidance planner   The planner suggests;
                          evaluates candidate     it does not directly
                          setpoints and publishes command PX4.
                          a proposal.             

  10\. Validate command   The flight controller   One authority enforces
                          rejects stale, invalid, command limits.
                          or out-of-bounds        
                          proposals and sends an  
                          accepted position       
                          setpoint to PX4.        

  11\. Return and land    On completion, a budget Search is useful only
                          limit, or a relevant    if the UAV can end the
                          fault, the mission      mission safely.
                          returns or enters a     
                          safety fallback.        

  12\. Report             A mission report        Evidence makes
                          records outcome,        evaluation repeatable.
                          coverage, detections,   
                          locations, and          
                          avoidance activity.     
  -----------------------------------------------------------------------

## 5. System architecture

``` mermaid
flowchart TD
    A["Natural-language instruction"] --> B["Mission interpreter and validation"]
    B --> C["Mission manager and preflight gates"]
    C --> D["Search and inspection planner"]
    D --> E["Flight controller: validate every setpoint"]

    F["RGB camera"] --> G["Survivor candidate detector"]
    G --> H["Optional VLM confirmation"]
    H --> I["3-D localisation and uncertainty"]
    I --> D
    I --> C

    J["Upward depth camera"] --> K["Debris detection"]
    K --> L["Track and estimate velocity"]
    L --> M["Predict trajectory"]
    M --> N["Estimate collision risk"]
    N --> O["Avoidance setpoint proposal"]
    O --> E

    P["LiDAR"] --> Q["2-D SLAM and occupancy map"]
    Q --> R["Map-based route planner"]
    D --> R
    R --> E

    E <--> S["PX4 Autopilot"]
    S <--> T["Gazebo physics and simulated sensors"]
    C --> U["Mission report and evaluation"]
```

**Core rule:** the `flight_controller` is the application's only
intended publisher to PX4 command topics (`/fmu/in/*`). Perception,
planning, and avoidance components publish observations or proposals.
The controller checks those proposals before forwarding accepted
setpoints.

### Main components

  -----------------------------------------------------------------------
  Component         Input             Main job          Output
  ----------------- ----------------- ----------------- -----------------
  Mission           Operator's        Parse intent and  Mission
  interpreter       sentence          constrain mission description
                                      parameters        

  Mission manager   Mission, health,  Gate start,       Mission commands
                    progress          monitor mission,  and report
                                      decide            
                                      return/finish     

  Search planner    Search bounds,    Generate coverage Search goals
                    pose, detections  lanes and         
                                      inspection        
                                      waypoints         

  Survivor detector RGB frames        Produce visual    Candidate
                                      candidates        detections

  VLM confirmation  Candidate image   Confirm, reject,  Semantic
                    crop              or leave          candidate state
                                      uncertain         

  Survivor          Image geometry    Estimate          3-D location
  localisation      and vehicle pose  candidate         
                                      position and      
                                      uncertainty       

  Debris detector   Depth frames and  Detect objects    Debris tracks
  and tracker       timestamps        and estimate      
                                      their motion      

  Trajectory        Tracks and UAV    Predict future    Risk state
  predictor and     state             separation and    
  risk estimator                      classify risk     

  Avoidance planner Risk and motion   Score candidate   Avoidance
                    estimates         evasive setpoints proposal

  SLAM and          LiDAR and         Build a 2-D map   Map-based route
  navigator         odometry          and route around  goals
                                      mapped obstacles  

  Flight controller PX4 telemetry and Validate commands PX4 setpoints and
                    proposals         and handle flight vehicle commands
                                      states            

  PX4               Setpoints and     Stabilise and     Vehicle motion
                    onboard estimates control the       
                                      multirotor        
  -----------------------------------------------------------------------

**Important distinction:** SLAM, survivor localisation, and odometry are
not synonyms. Odometry estimates motion; localisation estimates pose
relative to a frame or map; mapping builds an environment
representation; SLAM estimates pose and map together. The reported
mapping component is 2-D and does not establish GPS-denied flight.

## 6. Methodology and control logic

### 6.1 Mission interpretation and safety gates

The interpreter converts the instruction into explicit mission fields.
The mission manager checks required components and sensor freshness
before starting. Safety-increasing options, such as requiring debris
protection, should not be silently disabled by a model interpretation.

A simplified mission sequence is:

``` mermaid
stateDiagram-v2
    [*] --> WAIT_FOR_DATA
    WAIT_FOR_DATA --> PREFLIGHT: required data fresh
    PREFLIGHT --> PRESTREAM: checks pass
    PREFLIGHT --> REFUSED: checks fail
    PRESTREAM --> TAKEOFF: PX4 Offboard and arm accepted
    TAKEOFF --> SEARCH: target altitude reached
    SEARCH --> RETURN: complete, budget, battery or relevant fault
    RETURN --> LANDING: home or safe landing point reached
    LANDING --> COMPLETE: landed and disarmed
    SEARCH --> FAILSAFE: critical flight-safety violation
    TAKEOFF --> FAILSAFE: critical flight-safety violation
    FAILSAFE --> [*]: configured PX4 landing fallback
    REFUSED --> [*]
    COMPLETE --> [*]
```

This diagram is a conceptual summary. The exact state names and
transitions must be checked against the current controller and
mission-manager code.

### 6.2 Search planning

A search planner divides a rectangular area into overlapping lanes, then
visits candidate locations for additional views when necessary. The
camera footprint grows with altitude, but higher altitude can reduce
image detail. Lane spacing is therefore chosen to balance coverage and
overlap.

For a grid-based coverage estimate,

\[ C =
`\frac{N_{\text{observed cells}}}{N_{\text{cells in search area}}}`{=tex}
\]

where (C`\in[0,1]`{=tex}). This is geometric coverage, not proof that
every point was visually observable: walls, occlusion, and poor image
quality can leave a survivor unseen.

### 6.3 Survivor detection and confirmation

The reported baseline detector uses image colour and shape cues to
propose candidates. Temporal agreement across frames helps reject
transient detections. A local VLM may inspect a candidate crop and
assign a semantic outcome such as confirmed, rejected, or
low-confidence.

These stages answer different questions:

-   **Detection:** "Does this image region resemble the target?"
-   **Confirmation:** "Does the candidate appear to be a survivor?"
-   **Localisation:** "Where is the candidate in the world, and how
    uncertain is that estimate?"

The detector is a simulation baseline tuned to the simulated manikin,
not a general-purpose human detector.

### 6.4 3-D survivor localisation

The localiser combines image measurements with the UAV pose and camera
calibration. A pixel defines a ray through the camera. Intersecting that
ray with a ground or target-height plane provides an initial position;
observations from different viewpoints can improve the estimate.

The first estimate depends on assumptions about target height and ground
geometry. Errors increase if the target is elevated, the camera
calibration is wrong, the vehicle pose is stale, or the target is
partially occluded.

### 6.5 Debris tracking and prediction

Depth data is used to detect candidate debris objects. A tracker
associates detections across frames and estimates position and velocity.
The predictor estimates where each object may be in the near future. The
risk estimator compares the predicted debris path with the UAV's
predicted position and classifies the encounter.

The avoidance planner evaluates candidate setpoints under motion,
altitude, speed, clearance, and structure constraints. It sends a
proposal to the flight controller. The controller validates the proposal
and remains responsible for the actual PX4 command.

### 6.6 The actual control hierarchy

The control system has two different levels:

1.  **Application-level supervisory control:** decides which position
    setpoint should be pursued, when to search, when to detour, and when
    to return.
2.  **PX4 flight control:** estimates the vehicle state and performs the
    faster stabilisation and attitude/rate/motor-control loops.

The application uses position setpoints in Offboard mode. It does
**not** implement the full motor-level PID controller itself. A setpoint
is a desired state, not a guarantee that the aircraft instantly reaches
it. Vehicle inertia, attitude limits, controller response, and command
delay all affect the trajectory.

### 6.7 Safety and failure handling

Relevant checks include fresh telemetry, valid position and velocity,
acceptable flight envelope, setpoint bounds, mission budget, perception
availability, and the health of required planning components. A
mission-level fault can trigger return; a critical flight-level fault
can trigger the configured PX4 landing fallback.

A safe system must also report limitations honestly. Returning home is
not always possible if the vehicle cannot estimate its position, the
route is blocked, or the fault affects the controller itself.

## 7. Mathematics and physics

This section connects the important equations to the system. Equations
marked **background** explain standard theory; they should not be
claimed as custom application code unless the implementation confirms
that.

### 7.1 Coordinate frames and transformations

Robotics uses multiple coordinate frames: world/map, vehicle body,
camera, and autopilot local coordinates. A vector's numbers are
meaningful only when its frame is known.

A point in camera coordinates can be transformed into a world frame
using

\[ `\mathbf `{=tex}p_w = `\mathbf `{=tex}R\_{wc}`\mathbf `{=tex}p_c +
`\mathbf `{=tex}t\_{wc} \]

where: - (`\mathbf `{=tex}p_c) is the point in camera coordinates, in
metres; - (`\mathbf `{=tex}R\_{wc}) is the (3`\times3`{=tex}) rotation
from camera frame to world frame; - (`\mathbf `{=tex}t\_{wc}) is the
camera origin expressed in the world frame; - (`\mathbf `{=tex}p_w) is
the transformed point.

The equivalent homogeneous transformation is

\[
```{=tex}
\begin{bmatrix}\mathbf p_w\\1\end{bmatrix}
```
=
```{=tex}
\begin{bmatrix}\mathbf R_{wc}&\mathbf t_{wc}\\
\mathbf 0^\top&1\end{bmatrix}
\begin{bmatrix}\mathbf p_c\\1\end{bmatrix}
```
. \]

Rotations and axis conventions must be checked carefully when converting
between Gazebo, camera, ROS, and PX4 coordinates. PX4 commonly uses a
North-East-Down (NED) local convention, while many ROS and Gazebo
representations use East-North-Up (ENU). Swapping axes or reversing the
vertical sign can place a target on the wrong side of the UAV.

### 7.2 Multirotor physics

Newton's second law gives the basic translational model:

\[ m`\ddot{\mathbf p}`{=tex} =
`\mathbf `{=tex}F\_{`\mathrm{net}`{=tex}}, \]

where (m) is vehicle mass, (`\mathbf `{=tex}p) is position, and
(`\ddot{\mathbf p}`{=tex}) is acceleration. For an idealised quadrotor,

\[ m`\ddot{\mathbf p}`{=tex} = m`\mathbf `{=tex}g -
T`\mathbf `{=tex}R`\mathbf `{=tex}e_3 \]

under a compatible body-axis convention. Here (T) is total rotor thrust,
(`\mathbf `{=tex}R) is vehicle attitude, and (`\mathbf `{=tex}e_3) is
the body vertical unit vector. The sign depends on the chosen coordinate
convention.

At hover, vertical thrust balances weight:

\[ T `\approx `{=tex}mg. \]

To accelerate horizontally, a quadrotor tilts its thrust vector. That
means horizontal movement is not instantaneous: attitude must change,
acceleration develops, and the vehicle then builds velocity. This lag is
why an avoidance command issued too late can fail.

**Implementation boundary:** Gazebo models the simulated vehicle
physics, and PX4 performs its flight-control loops. The application
sends position setpoints; it does not directly command individual rotor
speeds.

### 7.3 Position, velocity, and odometry

A useful translational state is

\[ `\mathbf `{=tex}x =
```{=tex}
\begin{bmatrix}
p_x&p_y&p_z&v_x&v_y&v_z
\end{bmatrix}
```
\^{`\mathsf `{=tex}T}, \]

where position is measured in metres and velocity in metres per second.
The vehicle estimator also tracks attitude and other quantities.

Odometry provides an estimate of motion or pose over time. PX4's
estimator is distinct from the application's debris tracker and survivor
localiser. Those application modules consume vehicle pose; they do not
replace PX4's full vehicle-state estimator.

For a simple constant-velocity model over a time interval
(`\Delta `{=tex}t),

\[
```{=tex}
\begin{bmatrix}\mathbf p_{k+1}\\\mathbf v_{k+1}\end{bmatrix}
```
=
```{=tex}
\begin{bmatrix}\mathbf I&\Delta t\mathbf I\\
\mathbf 0&\mathbf I\end{bmatrix}
\begin{bmatrix}\mathbf p_k\\\mathbf v_k\end{bmatrix}
```
\+`\mathbf `{=tex}w_k, \]

where (`\mathbf `{=tex}w_k) represents unmodelled motion and process
noise. The model is an approximation; actual vehicle motion includes
acceleration and control response.

### 7.4 Camera geometry and 3-D localisation

Under a pinhole camera model, a 3-D camera-frame point ((X,Y,Z))
projects approximately to

\[ u = f_x`\frac{X}{Z}`{=tex}+c_x,`\qquad`{=tex} v =
f_y`\frac{Y}{Z}`{=tex}+c_y, \]

where ((u,v)) is the image pixel, (f_x,f_y) are focal lengths in pixels,
and ((c_x,c_y)) is the principal point. A pixel gives a viewing ray, not
a unique 3-D point. Depth, known geometry, or multiple views are needed
to recover distance.

If the ray is
(`\mathbf `{=tex}p(s)=`\mathbf `{=tex}c+s`\mathbf `{=tex}r) and the
target is assumed to lie on a plane (z=z_0), then

\[ s=`\frac{z_0-c_z}{r_z}`{=tex}. \]

This plane-intersection estimate becomes inaccurate when the target is
not on the assumed plane. The project's reported localisation method
uses camera geometry and vehicle pose with filtering; verify the current
implementation before attributing any one equation to a specific
function.

### 7.5 Uncertainty and covariance

An estimated position is not exact. Covariance describes uncertainty:

\[ `\boldsymbol`{=tex}`\Sigma `{=tex}=
`\mathbb `{=tex}E`\left[(\mathbf x-\hat{\mathbf x})
(\mathbf x-\hat{\mathbf x})^{\mathsf T}\right]`{=tex}. \]

The diagonal terms represent variances; their square roots are standard
deviations. A reported (1`\sigma`{=tex}) value is the estimator's
uncertainty estimate under its assumptions, not the measured error
itself. Measured localisation error requires comparing the estimate with
a reference position, typically simulator ground truth in offline
evaluation.

For horizontal position, the actual error can be measured as

\[ e\_{xy} = `\sqrt{(\hat x-x_{\mathrm{true}})^2+
      (\hat y-y_{\mathrm{true}})^2}`{=tex}. \]

### 7.6 Kalman filtering and debris tracking

A Kalman filter predicts an object's state and then corrects that
prediction when a new measurement arrives. For a linear model,

\[ `\hat{\mathbf x}`{=tex}*{k\|k-1} =
`\mathbf `{=tex}F`\hat{\mathbf x}`{=tex}*{k-1\|k-1}, `\qquad`{=tex}
`\mathbf `{=tex}P\_{k\|k-1} =
`\mathbf `{=tex}F`\mathbf `{=tex}P\_{k-1\|k-1}`\mathbf `{=tex}F\^`\mathsf `{=tex}T+`\mathbf `{=tex}Q.
\]

After receiving a measurement (`\mathbf `{=tex}z_k),

\[ `\mathbf `{=tex}K_k =
`\mathbf `{=tex}P\^-\_k`\mathbf `{=tex}H\^`\mathsf `{=tex}T
(`\mathbf `{=tex}H`\mathbf `{=tex}P\^-\_k`\mathbf `{=tex}H^`\mathsf `{=tex}T+`\mathbf `{=tex}R)^{-1},
\]

\[ `\hat{\mathbf x}`{=tex}\_k = `\hat{\mathbf x}`{=tex}\^-\_k+
`\mathbf `{=tex}K_k(`\mathbf `{=tex}z_k-`\mathbf `{=tex}H`\hat{\mathbf x}`{=tex}\^-\_k).
\]

Here (`\mathbf `{=tex}P) is state covariance, (`\mathbf `{=tex}Q) is
process-noise covariance, (`\mathbf `{=tex}R) is measurement-noise
covariance, and (`\mathbf `{=tex}K) is the Kalman gain. Intuitively, the
filter balances its motion prediction against the new observation,
weighted by their uncertainties.

For moving debris, the state can contain position and velocity:

\[ `\mathbf `{=tex}x = \[p_x,p_y,p_z,v_x,v_y,v_z\]\^`\mathsf `{=tex}T.
\]

A gravity-aware constant-acceleration prediction is

\[
`\mathbf `{=tex}p(t+`\tau`{=tex})=`\mathbf `{=tex}p(t)+`\mathbf `{=tex}v(t)`\tau`{=tex}+
`\frac12`{=tex}`\mathbf `{=tex}g`\tau`{=tex}\^2. \]

This assumes gravity is the dominant acceleration and ignores effects
such as drag, bouncing, and collisions. Prediction uncertainty generally
increases with the horizon.

### 7.7 Data association: Mahalanobis distance

A tracker must decide whether a new detection belongs to an existing
track. A common uncertainty-aware distance is

\[ d_M\^2 =
(`\mathbf `{=tex}z-`\hat{\mathbf z}`{=tex})\^`\mathsf `{=tex}T
`\mathbf `{=tex}S\^{-1} (`\mathbf `{=tex}z-`\hat{\mathbf z}`{=tex}), \]

where (`\mathbf `{=tex}z-`\hat{\mathbf z}`{=tex}) is the measurement
residual and (`\mathbf `{=tex}S) is the residual covariance. Unlike
ordinary Euclidean distance, this accounts for uncertainty in different
directions. The project material reports Mahalanobis gating followed by
Hungarian assignment for matching detections to tracks.

### 7.8 Collision risk and time to closest approach

Let relative position and velocity be

\[ `\mathbf `{=tex}r =
`\mathbf `{=tex}p\_{`\mathrm{debris}`{=tex}}-`\mathbf `{=tex}p\_{`\mathrm{UAV}`{=tex}},
`\qquad`{=tex} `\mathbf `{=tex}v_r =
`\mathbf `{=tex}v\_{`\mathrm{debris}`{=tex}}-`\mathbf `{=tex}v\_{`\mathrm{UAV}`{=tex}}.
\]

Under a constant-relative-velocity approximation, time to closest
approach is

\[ `\tau`{=tex}\^\* = -`\frac{\mathbf r^\mathsf T\mathbf v_r}`{=tex}
{`\mathbf `{=tex}v_r\^`\mathsf `{=tex}T`\mathbf `{=tex}v_r}. \]

The result must be restricted to the prediction interval. The predicted
separation is then evaluated against a contact radius and a larger
safety radius. A small separation in the near future indicates greater
risk than the same separation when the objects are moving apart.

The project material describes sampled trajectory evaluation for the
main risk decision, with the closed-form expression used as a
comparison. Gravity means the debris velocity changes, so the
constant-velocity formula is only an approximation.

### 7.9 Avoidance as constrained setpoint selection

The avoidance planner evaluates a finite set of candidate setpoints.
Conceptually, it chooses

\[ `\mathbf `{=tex}p\^\* =
`\arg`{=tex}`\min`{=tex}\_{`\mathbf `{=tex}p_i`\in`{=tex}`\mathcal `{=tex}F}
J(`\mathbf `{=tex}p_i), \]

where (`\mathcal `{=tex}F) is the set of candidates that satisfy safety
constraints and (J) is a cost combining collision risk, deviation from
the mission route, effort, and change from the previous command. The
selected point is still a proposal: the flight controller validates it
before sending it to PX4.

A candidate is not safe merely because it points away from a detected
object. It must account for the UAV's response delay, acceleration,
speed, altitude, structures, and predicted debris motion.

### 7.10 Feedback control and PID

A feedback controller compares a desired state with an estimated state.
For position,

\[ `\mathbf `{=tex}e_p =
`\mathbf `{=tex}p\_{`\mathrm{desired}`{=tex}}-`\mathbf `{=tex}p\_{`\mathrm{estimated}`{=tex}}.
\]

A classical PID controller has the form

\[ u(t)=K_Pe(t)+K_I`\int`{=tex}\_0\^t
e(`\lambda`{=tex}),d`\lambda`{=tex}+ K_D`\frac{de(t)}{dt}`{=tex}. \]

-   (K_P): responds to current error.
-   (K_I): accumulates error to reduce steady-state offset.
-   (K_D): responds to the rate of change and can add damping.

**Do not confuse theory with this project's implementation.** The
application is described as a supervisory position-setpoint controller;
PX4 performs the low-level flight-control loops. The PID equation
explains the control theory behind autopilots, not a claim that this
repository implements its own motor-level PID.

### 7.11 Search coverage and evaluation metrics

Coverage ratio:

\[ C = `\frac{N_{\mathrm{observed}}}{N_{\mathrm{total}}}`{=tex}. \]

Path length for waypoints
(`\mathbf `{=tex}w_1,`\ldots`{=tex},`\mathbf `{=tex}w_n):

\[ L = `\sum`{=tex}*{i=1}\^{n-1}
`\left`{=tex}\|`\mathbf `{=tex}w*{i+1}-`\mathbf `{=tex}w_i`\right`{=tex}\|\_2.
\]

For detector evaluation:

\[ `\mathrm{Precision}`{=tex}=`\frac{TP}{TP+FP}`{=tex},`\qquad`{=tex}
`\mathrm{Recall}`{=tex}=`\frac{TP}{TP+FN}`{=tex}, \]

\[ F_1=2`\frac{\mathrm{Precision}\cdot\mathrm{Recall}}`{=tex}
{`\mathrm{Precision}`{=tex}+`\mathrm{Recall}`{=tex}}. \]

For predicted positions (`\hat{\mathbf p}`{=tex}\_i) and reference
positions (`\mathbf `{=tex}p_i), the root-mean-square error is

\[ `\mathrm{RMSE}`{=tex} = `\sqrt{\frac{1}{N}\sum_{i=1}^{N}
\|\hat{\mathbf p}_i-\mathbf p_i\|_2^2}`{=tex}. \]

These metrics answer different questions: precision measures how many
reported positives were correct; recall measures how many true positives
were found; localisation error measures positional accuracy; coverage
measures area observed; and mission completion measures whether the
mission ended according to its success criteria.

## 8. ROS 2, PX4, and Gazebo

-   **ROS 2:** connects the autonomy modules through typed messages and
    topics.
-   **PX4:** autopilot software responsible for vehicle estimation,
    flight modes, stabilisation, and vehicle-level failsafes.
-   **Gazebo Harmonic:** simulates the environment, vehicle dynamics,
    and sensors.
-   **Micro XRCE-DDS Agent:** bridges selected PX4 uORB data to ROS 2
    through `/fmu/out/*` and accepts commands through `/fmu/in/*`.
-   **QGroundControl:** can be used to monitor a PX4 vehicle, but it is
    separate from the autonomy algorithm.

A ROS 2 node is a running process. A topic is a named stream of typed
messages. A publisher sends messages; a subscriber receives them. PX4
uses its internal uORB messaging system, which is not itself a ROS 2
topic system.

### Important interfaces

Exact names and message types can vary with the checked-out source
version. Verify these against the current workspace before relying on
them.

  ----------------------------------------------------------------------------
  Interface                                Purpose
  ---------------------------------------- -----------------------------------
  `/fmu/out/vehicle_odometry`              Vehicle pose and velocity estimate
                                           from PX4

  `/fmu/in/offboard_control_mode`          Declares the type of external
                                           setpoint being supplied

  `/fmu/in/trajectory_setpoint`            Sends the desired
                                           position/trajectory setpoint

  `/fmu/in/vehicle_command`                Requests vehicle actions such as
                                           mode changes, arm, or land

  `/camera/image_raw`                      Downward RGB image stream

  `/depth_up/image_raw`                    Upward depth image stream for
                                           debris detection

  `/perception/survivor/detections`        Survivor candidate detections

  `/perception/survivor/locations`         Localised survivor candidates

  `/perception/debris/tracks`              Tracked debris objects

  `/perception/debris/avoidance_command`   Proposed evasive setpoint

  `/planning/search/goal`                  Search/navigation goal

  `/mission/command`                       Mission-level commands
  ----------------------------------------------------------------------------

The intended command path is: **planner or avoidance proposal →
flight-controller validation → PX4 setpoint interface**.

## 9. Setup and running

These commands reflect the supplied project notes. They are not a
guarantee that a fresh installation will work without matching software
versions and dependencies.

### 9.1 Expected directory layout

``` text
~/Desktop/drones/
├── PX4-Autopilot/
└── ros2_ws/
```

The supplied scripts expect PX4 to be a sibling of `ros2_ws`.

### 9.2 Build the ROS 2 workspace

``` bash
cd ~/Desktop/drones/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
```

### 9.3 Start a hover trial

``` bash
cd ~/Desktop/drones/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
scripts/run_flight_trial.sh results/my_first_run hover
```

Inspect the generated report and verification files under
`results/my_first_run/`.

### 9.4 Run a natural-language mission

``` bash
cd ~/Desktop/drones/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
python3 scripts/survivor/make_worlds.py
INTERPRETER=rules HEADLESS=0 LIGHT=1 \
  scripts/mission/run_instruction.sh \
  "Search the whole site for survivors and avoid falling debris." multi demo_site
```

Use the script's own prompts to review and confirm the mission. For an
urban scenario, the supplied project notes identify
`scripts/disaster/run_demo.sh` as the demo entry point.

### 9.5 Run tests

``` bash
cd ~/Desktop/drones/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
cd src/uav_autonomy
python3 -m pytest test -q
```

Use the actual result from the current run when reporting test totals.
Test counts can change as code changes.

### 9.6 Find the evidence

Look for: - `mission_report.json` for mission outcome and detections; -
`verification.json` for flight-log checks; - `flight.ulg` for PX4 flight
logs; - scenario-specific files under `results/`; - scoring scripts
under `scripts/mission/`, `scripts/survivor/`, and `scripts/slam/`.

## 10. Results

The figures below are reported in the supplied project material. They
should be reproduced from the actual evidence files before final
submission, especially if code or result folders have changed.

  -------------------------------------------------------------------------
  Evaluation area         Reported result         Interpretation and caveat
  ----------------------- ----------------------- -------------------------
  Repeated small-world    12/12 completed and     A useful repeatability
  missions                landed                  result, but a small
                                                  sample

  Survivor localisation   Median horizontal error Simulation-ground-truth
                          reported as about 0.085 comparison; not a
                          m in site repeats       real-world accuracy
                                                  guarantee

  Debris repeat trials    0 collisions reported   Release setup and tested
                          across 36 released      conditions limit
                          boxes                   generalisation

  Fault injection         8 fault types reported  One known gap: no report
                          as ending in landing    remains if the mission
                                                  manager itself dies

  Live VLM missions       Reported confirmed      The VLM can still reject
                          instances with no       some true-survivor views
                          non-survivors confirmed 
                          in the small evaluation 

  Urban exterior missions 10/10 in one reported   Other urban batches
                          batch completed and     included failsafes; the
                          landed                  complete record must
                                                  include failures

  Urban SLAM              Reported RMSE range     Accuracy degraded in some
                          approximately 0.5--2.8  repetitive urban geometry
                          m                       

  Test suite              Supplied notes report   Run the tests again and
                          hundreds of passing     copy the actual current
                          tests plus skips and    output
                          style-lint failures     
  -------------------------------------------------------------------------

### How to interpret these results

-   **A completed mission is not the same as perfect perception.** A UAV
    can land safely while missing a survivor.
-   **Zero collisions in a finite simulation batch is not proof of
    universal safety.** It only describes the tested scenarios.
-   **Localisation error and uncertainty are different.** Error compares
    against a reference; uncertainty is the estimator's own confidence
    estimate.
-   **Simulation evidence is not field validation.** Wind, sensor noise,
    lighting, GNSS degradation, hardware vibration, and real debris
    dynamics may change performance.

Keep unsuccessful runs in the report. Report the scenario, failure mode,
and any subsequent fix rather than silently excluding failures.

## 11. Limitations and future work

### Current limitations

-   The project is simulation-only; no real UAV flight is claimed.
-   The survivor detector is tuned to a simulated manikin and is not a
    general human detector.
-   VLM confirmation is optional and can reject genuine survivors under
    difficult viewpoints.
-   Falling-debris avoidance requires enough detection and reaction
    time; late or incomplete depth observations can defeat it.
-   The described SLAM pipeline is 2-D and does not establish GPS-denied
    navigation or full 3-D mapping.
-   Urban mapping accuracy is weaker in some repetitive environments.
-   The system has not established robustness to real wind, realistic
    sensor noise, or all possible structural layouts.
-   A failure of the mission manager can leave the system without its
    normal mission report.

### Future work

1.  Evaluate with more varied survivor appearances, lighting, occlusion,
    and sensor noise.
2.  Improve VLM reliability and latency.
3.  Improve debris prediction and map-aware avoidance for short-warning
    threats.
4.  Evaluate localisation and mapping under GNSS-denied conditions
    before claiming GPS-denied autonomy.
5.  Add explicit recovery and reporting behaviour for mission-manager
    failure.
6.  Re-run larger, reproducible batches and publish the raw evidence and
    scoring scripts.
7.  Validate safety on hardware only after staged simulation and bench
    testing.

## 12. Repository guide

The following is a guide to the layout described in the supplied project
material. Confirm the current paths before release.

  -----------------------------------------------------------------------
  Path                                Purpose
  ----------------------------------- -----------------------------------
  `PX4-Autopilot/`                    PX4 source tree, expected beside
                                      the ROS workspace

  `ros2_ws/src/uav_autonomy/`         Autonomy nodes and logic

  `ros2_ws/src/uav_autonomy/test/`    Unit tests

  `ros2_ws/src/uav_interfaces/`       Project-specific ROS message
                                      definitions

  `ros2_ws/src/px4_msgs/`             PX4 message definitions

  `ros2_ws/scripts/`                  Launchers, scenario runners,
                                      evaluation scripts

  `ros2_ws/docs/`                     Technical notes, architecture,
                                      evaluation documents

  `ros2_ws/results/`                  Simulation logs, reports, figures,
                                      and batch results

  `ros2_ws/simulation/`               Additional simulation experiments,
                                      if present
  -----------------------------------------------------------------------

Before publishing, ensure that the repository actually contains the
assets referenced by the README. Avoid linking to files that exist only
on a developer's laptop or are excluded by `.gitignore`.

## 13. Conclusion

This project explores an integrated UAV disaster-search pipeline:
natural-language mission setup, coverage planning, survivor detection
and localisation, moving-debris tracking and prediction, risk-based
avoidance, supervisory flight control, and safety-oriented return and
landing. The key architectural decision is to separate perception and
planning from the final flight-command authority. The application
proposes actions; the flight controller validates them; PX4 handles the
fast vehicle-control loops.

The project has useful simulation evidence, but the evidence must be
interpreted within its limits. A strong next step is not simply adding
more algorithms. It is improving robustness, making every experiment
reproducible, publishing failures alongside successes, and clearly
distinguishing tested capabilities from planned work.

## 14. References

### Base paper

Wang et al., "Towards Realistic UAV Vision-Language Navigation:
Platform, Benchmark, and Methodology," ICLR 2025.\
- [arXiv paper](https://arxiv.org/abs/2410.07087) - [ICLR paper
page](https://iclr.cc/virtual/2025/poster/28193) - [Project
page](https://prince687028.github.io/Travel)

The project is inspired by the broader problem of language-conditioned
UAV navigation. Do not describe this implementation as a reproduction of
the base paper unless the paper's method, benchmark, and evaluation have
actually been reproduced.

### Official software documentation

-   [ROS 2 Jazzy
    documentation](https://docs.ros.org/en/jazzy/index.html)
-   [PX4 ROS 2 user
    guide](https://docs.px4.io/main/en/ros2/user_guide.html)
-   [PX4 Offboard
    mode](https://docs.px4.io/main/en/flight_modes/offboard.html)
-   [PX4 controller
    diagrams](https://docs.px4.io/main/en/flight_stack/controller_diagrams.html)
-   [PX4
    EKF2](https://docs.px4.io/main/en/advanced_config/tuning_the_ecl_ekf.html)
-   [PX4 Gazebo simulation](https://docs.px4.io/main/en/sim_gazebo_gz/)
-   [Gazebo Harmonic
    documentation](https://gazebosim.org/docs/harmonic/getstarted/)
-   [Micro XRCE-DDS
    documentation](https://micro-xrce-dds.docs.eprosima.com/en/latest/)
-   [QGroundControl documentation](https://docs.qgroundcontrol.com/)
-   [Ollama Gemma models](https://ollama.com/library/gemma3)

### Mathematical and robotics foundations

1.  R. E. Kalman, "A New Approach to Linear Filtering and Prediction
    Problems," *Journal of Basic Engineering*, 1960.
2.  H. W. Kuhn, "The Hungarian Method for the Assignment Problem,"
    *Naval Research Logistics Quarterly*, 1955.
3.  P. E. Hart, N. J. Nilsson, and B. Raphael, "A Formal Basis for the
    Heuristic Determination of Minimum Cost Paths," *IEEE Transactions
    on Systems Science and Cybernetics*, 1968.
4.  S. Macenski and I. Jambrecic, "SLAM Toolbox: SLAM for the Dynamic
    World," *Journal of Open Source Software*, 2021,
    [doi:10.21105/joss.02783](https://joss.theoj.org/papers/10.21105/joss.02783).
5.  D. Mellinger and V. Kumar, "Minimum Snap Trajectory Generation and
    Control for Quadrotors," *IEEE ICRA*, 2011.
6.  P. Fiorini and Z. Shiller, "Motion Planning in Dynamic Environments
    Using Velocity Obstacles," *The International Journal of Robotics
    Research*, 1998.
7.  H. Choset, "Coverage for Robotics: A Survey of Recent Results,"
    *Annals of Mathematics and Artificial Intelligence*, 2001.
8.  R. Hartley and A. Zisserman, *Multiple View Geometry in Computer
    Vision*, 2nd ed., Cambridge University Press, 2004.
9.  S. Thrun, W. Burgard, and D. Fox, *Probabilistic Robotics*, MIT
    Press, 2005.

## 15. Glossary and beginner learning path

### Glossary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  UAV                                 Unmanned aerial vehicle

  ROS 2                               Middleware that lets robot software
                                      exchange messages

  PX4                                 Autopilot software for estimating
                                      and controlling the vehicle

  SITL                                Software-in-the-loop simulation

  VLM                                 Vision-language model that
                                      processes images and language

  Setpoint                            Desired position or state for the
                                      controller to follow

  Odometry                            Estimate of motion or pose over
                                      time

  EKF                                 Extended Kalman filter, a
                                      state-estimation method for
                                      nonlinear systems

  Covariance                          Mathematical representation of
                                      uncertainty

  SLAM                                Simultaneous localisation and
                                      mapping

  Occupancy grid                      Map divided into cells labelled
                                      free, occupied, or unknown

  A\*                                 Search algorithm for finding a
                                      low-cost route through a graph

  Data association                    Matching a new detection to an
                                      existing tracked object

  Collision risk                      Estimated likelihood or severity of
                                      an encounter based on predicted
                                      separation

  Failsafe                            Predefined fallback when normal
                                      operation is unsafe or unavailable
  -----------------------------------------------------------------------

### Suggested learning order

1.  Read the architecture diagram and toy example.
2.  Learn coordinate frames, vectors, and camera projection.
3.  Run a basic simulation and inspect odometry and PX4 status.
4.  Trace the mission manager and search planner.
5.  Study survivor detection, localisation, and uncertainty.
6.  Study debris tracking, trajectory prediction, and collision risk.
7.  Trace the avoidance proposal through the flight controller to PX4.
8.  Re-run tests and evaluation scripts; record the actual output and
    keep failed cases.

------------------------------------------------------------------------

**Submission checklist** - \[ \] Verify all team details, faculty guide,
department, and academic year. - \[ \] Confirm the Amrita logo file
exists at `amrita.png`, or update the relative path. - \[ \] Confirm all
source paths, commands, topics, message types, and result figures
against the current repository. - \[ \] Re-run the test suite and
replace old test counts with current results. - \[ \] Ensure the base
paper and all required project assets are available in the GitHub
repository. - \[ \] Include the project presentation and any separate
report files required by the faculty. - \[ \] Review all claims about
SLAM, VLM confirmation, and fault handling before the viva.
