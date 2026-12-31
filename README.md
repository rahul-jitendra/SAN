# Scene-Aided Navigation (SAN) — Flight Test Results

This folder contains flight test data, onboard/external video footage, telemetry logs, and annotated trajectory maps for our **Scene-Aided Navigation (SAN)** GPS-denied UAV experiments over a `5.25 m × 5.25 m` (`7 × 7` cell, `0.75 m` grid) patterned testbed.

---

## SAN Algorithm & Flight Mechanism

The SAN pipeline enables GPS-denied autonomous navigation and precision landing by combining **Visual-Inertial Odometry (VIO / SimpleVO + rangefinder scale)** with periodic **scene-based visual localization** against a pre-mapped overhead reference (`SAN_Map.jpg.jpeg`):

1. **Test Conditions**:
   - Evaluated across multiple flight runs at **1.5 m** and **2.0 m** AGL altitudes.
   - Controlled slow-flight cruise speed around **0.25 m/s** (with ArduPilot safety caps `horiz = 0.30 m/s`, `vert = 0.25 m/s`, `max_tilt = 6°`).
2. **Hover → Estimate → Move Mechanism**:
   - **Move**: The UAV navigates between planned waypoints in `GUIDED` mode using VIO + EKF3 external navigation fusion.
   - **Hover**: At periodic intervals (`localize_interval_s = 5.0 s`), the controller brakes and hovers stationary (`san_hover_wait_s = 1.2 s`) to eliminate motion blur and tilt-induced perspective distortion.
   - **Estimate & Correct**: A downward-facing camera frame (`320×240`) is matched against the reference map to estimate the UAV's absolute `(x, y, yaw)` pose and compute the accumulated VIO drift. The position estimate is corrected before commanding the next waypoint leg.
   - **Verify & Land**: Upon reaching the final waypoint, the UAV hovers to verify the landing spot via SAN (`final_land_tol_m = 0.25 m`), performs a `GUIDED` pre-descent with XY hold to `~0.45–0.50 m`, and executes `NAV_LAND`.

---

## Contents

### 1. Logged Autonomous Run (`2026-12-11_16-17-49_san/`, ~1.5 m AGL)
- `SAN_Map.jpg.jpeg` — Overhead reference map (`5.25 m × 5.25 m`).
- `SAN_Map_trajectory.jpg` — Annotated map comparing:
  - **Actual SAN-corrected trajectory** (`actual_path_xy`) vs. **raw uncorrected VIO** (`vio_raw_path_xy`) and **planned waypoints**.
  - **SAN visual fixes & drift corrections**:
    - `Fix 0 (INITIAL)`: `(0.49, 2.17) m`, `24` inliers, confidence `0.886`
    - `Fix 1 (SAN_HOVER_WAIT)`: `(0.30, 3.84) m`, drift correction `0.208 m`, `34` inliers
    - `Fix 2 (SAN_HOVER_WAIT)`: `(1.50, 4.30) m`, drift correction `0.115 m`, `29` inliers
    - `Fix 3 (SAN_HOVER_WAIT)`: `(2.78, 4.28) m`, drift correction `0.163 m`, `32` inliers
    - `Fix 4 (VERIFY_LANDING)`: `(3.63, 4.24) m`, drift correction `0.157 m`, `56` inliers, confidence `0.903`
  - **Landing**: Target `(3.48, 4.18) m` → Final logged position `(3.37, 4.16) m` (`0.11 m` error).
- `footage.avi` — Onboard downward-facing camera recording with telemetry HUD.
- `flight_test.mp4` — External ground-view flight test video.
- `san_mission_paths.json`, `session_summary.json`, `telemetry.csv`, `terminal.log` — Full mission state, waypoints, VIO/SAN paths, and flight controller logs.

### 2. Reference Map & External Flight Test (`images/`, `videos/`)
- `images/SAN_Map.jpg.jpeg` — Overhead reference map.
- `images/SAN_Map_trajectory.jpg` — Annotated trajectory & SAN correction steps derived from `videos/flight_test.mp4`.
- `videos/flight_test.mp4` — External flight test video.
