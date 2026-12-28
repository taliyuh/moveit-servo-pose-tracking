<div align="center">

# moveit-servo-pose-tracking

**Give a robot arm a pose, and it goes there, correcting itself 100 times a second. Move the target, and it follows.**

[![ROS 2 package](https://img.shields.io/badge/ROS_2-package-56692c?style=flat-square&labelColor=1f2328)](https://docs.ros.org/)
[![MoveIt Servo](https://img.shields.io/badge/MoveIt-Servo-56692c?style=flat-square&labelColor=1f2328)](https://moveit.picknik.ai/main/doc/examples/realtime_servo/realtime_servo_tutorial.html)
[![UR5 + RG6](https://img.shields.io/badge/UR5-%2B_RG6-56692c?style=flat-square&labelColor=1f2328)](https://www.universal-robots.com/)
[![Gazebo supported](https://img.shields.io/badge/Gazebo-supported-56692c?style=flat-square&labelColor=1f2328)](https://gazebosim.org/)

[How it works](#how-it-works) · [One cycle](#one-cycle) · [States](#states) · [Limits](#limits) · [Quick start](#quick-start)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-dark.webp">
  <img src="docs/media/hero-light.webp" width="100%" alt="A UR5 arm picks up a LEGO brick and places it, while a flowchart beside the video shows which step runs: move_group, Servo or the gripper">
</picture>

<div align="center">

*A real UR5 runs [`scripts/lego1.py`](scripts/lego1.py). After the approach, every motion is just one target pose. Waits for the gripper are sped up.*

</div>

MoveIt Servo takes **velocities**. Tasks think in **poses**. This package is the controller in between: it closes the loop on the
measured pose, keeps the motion smooth, and stops when something is wrong.

---

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/system-dark.svg">
  <img src="docs/media/system-light.svg" width="100%" alt="Block diagram. Your node sends a goal to move_group, which plans one joint trajectory, or a target pose to servo_pose_interface. There the measured pose is subtracted, the error goes through a P or PID controller and speed and acceleration limits, and a twist goes to MoveIt Servo. A switch, set_state, decides which path drives the UR5. The measured pose from TF closes the loop.">
</picture>

The green part is this package. `move_group` handles the big, planned moves. Servo handles the small ones, where the target may still
be moving. `set_state()` swaps the controllers between them.

### One cycle

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/cycle-dark.svg">
  <img src="docs/media/cycle-light.svg" width="100%" alt="One cycle of the control loop, every 10 ms: pose error, divergence check, P or PID, same arrival time, speed limit, singularity guard in beta, acceleration limit, then the twist is sent. It ends when the target is reached. It sends zero velocity and drops the target when the error keeps growing or Servo reports a singularity, a collision or a joint limit.">
</picture>

### Position and rotation arrive together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/arrival-dark.webp">
  <img src="docs/media/arrival-light.webp" width="100%" alt="The arm moves in Gazebo while a chart shows position and rotation error falling to zero together in 4 seconds">
</picture>

One move in Gazebo, 0.57 m and 0.50 rad. The curves are read from the recording of the package's own live plot.

### States

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/states-dark.svg">
  <img src="docs/media/states-light.svg" width="100%" alt="State machine: OFF, IDLE, MOVING, PAUSED, DETOUR and HALTED_ERROR, with the call or event that leads from one to the next">
</picture>

### On the real arm

<img src="docs/media/live-plots.webp" width="100%" alt="The real arm moves next to a laptop with live plots of the pose error">

`tools/servo_plot` and `tools/rotation_plot` show target, pose and error while the arm moves.

---

## Limits

| | Position | Rotation |
|---|---|---|
| Tolerance | 1 mm | 0.005 rad |
| Top speed | 0.3 m/s | 1 rad/s |
| Acceleration | 1.5 m/s² | 1 rad/s² |

- **Servo's collision checking is off** in this configuration. Plan the big moves with `move_group`, and servo close to the target.
- **Avoiding singularities is in beta.** Stopping before them works; going around them is experimental.
- **Turn it off when you are done.** While servoing is on, `move_group` cannot move the arm.
- **It belongs to a workspace.** Robot description and MoveIt configuration come from the Robot40 packages; for another arm, change the frames and controllers in the configuration.

---

## Quick start

```bash
ros2 launch robot40_right_ur5_moveit_config move_group.launch.py
```

```bash
ros2 launch robot40_servo servo.launch.py
```

Then, in your node:

```python
from robot40_servo.core_control import ServoClient

self.servo = ServoClient(self)      # self is your rclpy Node

self.servo.set_state(True)          # velocity controller on
self.servo.move_to_pose(pose)       # geometry_msgs/Pose, returns when it is there
self.servo.set_state(False)         # give the arm back to move_group
```

To follow a moving target, publish a `PoseStamped` to `/servo_pose_interface/target_pose` as often as you like.

<details>
<summary><b>Recipe: 10 cm down from here</b></summary>
<br>

```python
t = self.tf_buffer.lookup_transform('base_link', 'right_arm_tool0', rclpy.time.Time())

pose = Pose()
pose.position.x = t.transform.translation.x
pose.position.y = t.transform.translation.y
pose.position.z = t.transform.translation.z - 0.10
pose.orientation = t.transform.rotation

self.servo.move_to_pose(pose)
```

</details>

<details>
<summary><b>Recipe: turn 15° around the tool</b></summary>
<br>

```python
from scipy.spatial.transform import Rotation as R

t = self.tf_buffer.lookup_transform('base_link', 'right_arm_tool0', rclpy.time.Time())
q = t.transform.rotation

now = R.from_quat([q.x, q.y, q.z, q.w])
turn = R.from_euler('z', 15, degrees=True)
target = (now * turn).as_quat()     # turn * now would rotate around the world axis

pose = Pose()
pose.position.x = t.transform.translation.x
pose.position.y = t.transform.translation.y
pose.position.z = t.transform.translation.z
pose.orientation.x, pose.orientation.y, pose.orientation.z, pose.orientation.w = target

self.servo.move_to_pose(pose)
```

</details>

<details>
<summary><b>What is where</b></summary>
<br>

| | |
|---|---|
| `robot40_servo/servo_pose_interface.py` | the control loop |
| `robot40_servo/core_control.py` | `ServoClient` and `GripperClient` |
| `robot40_servo/servo_lifecycle.py` | swaps the controllers |
| `robot40_servo/singularity_guard.py` | slows down and detours near singularities (beta) |
| `scripts/` | `lego1` (the video above), `aruco_control` (follow a marker), `keyboard_teleop` |
| `tools/` | `servo_plot`, `rotation_plot` and small motion tests |

</details>

---

<div align="center">

**More of my work**<br>
[drone-control](https://github.com/taliyuh/drone-control) · [precise-manipulation](https://github.com/taliyuh/precise-manipulation) · [semantic-grasp-sort](https://github.com/taliyuh/semantic-grasp-sort) · [tiago-collision-prediction](https://github.com/taliyuh/tiago-collision-prediction) · [swarm-herding-drone](https://github.com/taliyuh/swarm-herding-drone) · [lol-match-predictor](https://github.com/taliyuh/lol-match-predictor) · [ecg-signal-analyser](https://github.com/taliyuh/ecg-signal-analyser)

</div>
