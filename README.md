# ArmVision

A robot-arm control stack written from first principles in ROS 2 and simulated in Isaac Sim: inverse kinematics, trajectory generation, and a custom computed-torque controller, orchestrated behind a single "move to pose" action.

![ArmVision demo](docs/demo.gif)
<!-- Add a short GIF of the arm moving to a target in Isaac Sim -->

## Overview

ArmVision is a personal capstone in classical manipulator robotics. Every stage between "go to this pose" and "apply these joint torques" is implemented by hand rather than delegated to MoveIt or a stock controller.

A `MoveToPose` request flows through four nodes:

1. **Kinematics** (`kinematics`): solves inverse kinematics for the target pose.
2. **Trajectory** (`trajectory`): plans a smooth joint-space trajectory to the IK solution.
3. **Controller** (`robo_controller`): tracks the trajectory with computed-torque control and outputs joint efforts.
4. **Motion executor** (`motion_executor`): exposes the `move_to_pose` action and chains the three steps, with cancellation handled at every stage.

## Robot

A custom 3-DOF arm with a claw and a stereo camera pair, described in `armvision_description` (URDF/xacro with custom meshes). Simulated in NVIDIA Isaac Sim with effort-controlled joints.

## Inverse kinematics

Damped least-squares IK on SE(3), built on Pinocchio:

- The pose error combines translation with the SO(3) log of the rotation error, using the log Jacobian to linearize the rotational part.
- Each step solves Δq = Jᵀ(JJᵀ + λ²I)⁻¹e and integrates on the configuration manifold, clamping to joint limits.
- A `position_only` flag zeroes the rotational weights, which a 3-DOF arm needs for most targets.

## Trajectory generation

Cubic polynomials in joint space with zero velocity at both ends:

q(t) = a₀ + a₂t² + a₃t³, with a₂ = 3(q_f − q₀)/T² and a₃ = −2(q_f − q₀)/T³

Positions, velocities and accelerations are sampled at 1 kHz and sent to the controller as a `JointTrajectory`.

## Computed-torque controller

`robo_controller` is a custom `ros2_control` controller plugin that serves the `FollowJointTrajectory` action. Each control step computes

τ = RNEA(q, q̇, q̈_d + K_v(q̇_d − q̇) + K_p(q_d − q))

which equals M(q)(q̈_d + K_v ė + K_p e) + C(q, q̇)q̇ + g(q). Inverting the full dynamics turns each joint's tracking error into a linear second-order system, so the gains are set directly from a natural frequency and damping ratio: K_p = ω_n², K_v = 2ζω_n (ω_n = 5 rad/s, ζ = 1, critically damped). Trajectories are handed to the real-time loop through `realtime_tools` buffers.

Because the arm is fully actuated, its dynamics can be inverted exactly. That makes computed torque the natural baseline before moving to underactuated systems.

## Isaac Sim integration

Isaac Sim has no native `ros2_control` plugin, so effort commands and joint states are bridged over topics with `TopicBasedSystem` and an Action Graph triggered on every physics step. Setup details are in `ros/src/armvision_description/isaac_config.md`.

## Stereo perception (in progress)

`training/simulation/` captures stereo pairs from the arm's cameras in Isaac Sim, computes disparity with OpenCV's StereoSGBM, triangulates depth from the camera baseline and focal length, and compares it against Isaac's ground-truth depth.

## Repository structure

```
ros/
  src/kinematics/             IK service (Pinocchio, damped least squares)
  src/trajectory/             cubic joint-trajectory service
  src/robo_controller/        computed-torque ros2_control plugin
  src/motion_executor/        MoveToPose action orchestrating IK, trajectory, control
  src/armvision_description/  URDF/xacro, meshes, launch files, Isaac Sim notes
  build.sh                    colcon build helper
  commands.sh                 example MoveToPose goals
training/simulation/          Isaac Sim stereo capture and depth triangulation
```

## Running

```bash
cd ros
./build.sh
source install/setup.bash

# With the Isaac Sim stage running (see isaac_config.md):
ros2 launch armvision_description isaac.launch.py

# Send an example goal
./commands.sh reset
```

## What's next

Extending from fully actuated arms to underactuated systems and optimal control (LQR, trajectory optimization) in [Drake_robotics](https://github.com/Kalzemic/Drake_robotics).
