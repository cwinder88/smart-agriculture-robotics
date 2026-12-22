# Smart Agriculture Robotics Simulation (ROS 2 / Gazebo)

ROS 2 Jazzy / Gazebo smart-agriculture rover simulation: camera crop monitoring, rule-based health scoring, LiDAR row following, local field mapping, and verified coverage planning.

## What it does
- Camera crop monitoring
- Rule-based crop health scoring
- LiDAR row following with obstacle stop
- Local field mapping
- Verified coverage planning

## Verified results
- Camera: 640x480 at 6.186 Hz
- green_ratio: 0.2185
- Rule-based health_score: 0.820
- LiDAR obstacle stop: front_distance 0.91 m
- Local map: 200x200, 63 scans, 84 occupied cells
- Planned coverage: 100%, 3 lanes, 6 waypoints, 13.40 m

## Honest limits
- Simulation only; no real-world hardware validation
- Rule-based scoring only — no ML and no disease detection
- Local map only, not full SLAM
- Coverage is planned, not rover-executed
