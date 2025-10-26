# Lidar-Based Exploration

This project implements a **frontier-based exploration system** using **2D LIDAR sensing** and an **RRT\*** planner within the **ROS framework**.  
It was developed as part of the Universitat de Girona – Intelligent Field and Robotic Systems Master program.

---

## Overview
- **Exploration Strategy**: Frontier-based exploration with entropy-based information gain.
- **Target Selection**: Clusters of frontier points are scored by distance, size, heading alignment, and information gain.
- **Path Planning**: RRT\* algorithm generates smooth, near-optimal, collision-free paths.
- **Control**: A simple velocity controller executes the planned trajectory.
- **Validation**: Implemented in both **Stonefish simulation** and **real-world experiments**.

---

## System Components
- **State Validity Checker**  
  Ensures candidate poses and paths maintain safe clearance from obstacles.
- **Frontier Detector**  
  Identifies frontier cells (free space adjacent to unknown space), clusters them, and scores clusters using a weighted metric.
- **Online Planner**  
  Uses RRT\* to compute paths, with recovery behaviors if planning fails.
- **Controller**  
  Executes paths at 10 Hz using proportional control on distance and heading error.
- **Goal Manager**  
  Manages exploration goals, queues them, and ensures only valid goals are pursued.

---

- The following catkin packages must also be installed in the workspace:
**turtlebot_simulation**
**turtlebot_description**
**kobuki_description**

- To run the program in simulation:
**roslaunch planning simulation.launch**

- To try the simulation in an open environment:
**Change turtlebot_planning.scn to turtlebot_planning_open.scn in turtlebot_basic.launch**
