# go2-ros2-setup

ROS2 Jazzy colcon workspace for the Unitree Go2 Air navigation stack.
Contains third-party ROS2 packages used by
[go2-nav-slam](https://github.com/meetsitaram/go2-nav-slam).

## Packages

| Package | Source | Purpose |
|---------|--------|---------|
| explore_lite | [m-explore-ros2](https://github.com/robo-friends/m-explore-ros2) | Frontier-based autonomous exploration |
| explore_lite_msgs | m-explore-ros2 | Message definitions for explore_lite |

The `map_merge` package from m-explore-ros2 is excluded (`COLCON_IGNORE`)
since we only need single-robot exploration.

## Setup

```bash
# Prerequisites: ROS2 Jazzy installed system-wide
sudo apt install -y ros-jazzy-nav2-bringup ros-jazzy-rviz2

# Clone with submodule
git clone --recurse-submodules https://github.com/meetsitaram/go2-ros2-setup.git
cd go2-ros2-setup

# Install dependencies and build
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-select explore_lite_msgs explore_lite
```

## Usage

```bash
source /opt/ros/jazzy/setup.bash
source install/setup.bash

# explore_lite is now available as a ROS2 node
ros2 run explore_lite explore --ros-args -p costmap_topic:=/global_costmap/costmap
```

## Platform

- **OS**: Ubuntu 24.04 (Noble Numbat)
- **ROS2**: Jazzy Jalisco
- **Hardware**: NVIDIA Jetson Thor (aarch64/sbsa), JetPack 7
- **Python**: 3.12
