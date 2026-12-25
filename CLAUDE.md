# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What it is
`radar_robotcar_player`: a ROS 1 Noetic C++ node that plays the cameras, Velodyne lidars and GPS/INS of the
Oxford Radar RobotCar dataset in real time, one node per simulated agent, each in its own namespace and TF prefix.
It is the test tool of CURB-OSG (Steinke et al., IROS 2025, DOI 10.1109/IROS60139.2025.11245861); the method itself is
in https://github.com/robot-learning-freiburg/CURB-OSG, which uses this repository as a submodule.

## Build and run
- `catkin build` in a Noetic workspace. Dependencies: OpenCV, PCL, cv_bridge, tf, robot_state_publisher.
- `roslaunch radar_robotcar_player radar_robotcar_standalone.launch` (edit the paths first; the README gives an older name).
- `launch/radar_robotcar.launch` is the file to include, once per agent, with `ns` and `tf_prefix`.

## Architecture
- `src/radar_robotcar_player_node.cpp`: parameters, common start time, one thread per sensor stream.
- `src/radar_robotcar_player.cpp`: classes `mono`, `stereo`, `lidar`, `gps`. Every thread waits until
  `now - t0_wall` reaches `stamp - t0_oxford`, and skips frames when it is more than two periods late.
- `launch/urdf/robotcar.xml`: fixed sensor frames.
- Image and lidar threads wait for a subscriber. The process does not exit when the data ends.
- Every stream list needs at least 1000 stamps after clipping (`get_average_frametime_nsecs`).

## Docker (added for replication)
- `docker/fetch_data.py <data>`: official public sample (no account), only the needed files.
- `Dockerfile`, `docker/demo/`: two agents through the authors' launch file, a recorder and `check.py`, which compares
  the messages with the dataset files. `docker run --rm -v <data>:/data:ro <image>`; `-e RATE=1.0` for real time.
- `docker/patches/`: small suggested changes, applied only with `--build-arg PATCHES=all`. Exit code without the known pose shift; `STRICT=1` asks for all criteria.
