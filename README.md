<div align="center">

# moveit-servo-pose-tracking

**Give a robot arm a pose, and it goes there, correcting itself 100 times a second. Move the target, and it follows.**

[![Middleware](https://img.shields.io/badge/ROS_2-package-22314E)](https://docs.ros.org/)
[![Control](https://img.shields.io/badge/MoveIt-Servo-1F6FEB)](https://moveit.picknik.ai/main/doc/examples/realtime_servo/realtime_servo_tutorial.html)
[![Robot](https://img.shields.io/badge/UR5-%2B_RG6-D9772B)](https://www.universal-robots.com/)
[![Simulator](https://img.shields.io/badge/Gazebo-supported-8A63D2)](https://gazebosim.org/)

<img src="docs/media/hero.webp" width="100%" alt="A UR5 arm picks up a LEGO brick and places it, while the matching steps of the script light up beside the video">

*A real UR5 runs [`scripts/lego1.py`](scripts/lego1.py). After the approach, every motion is just one target pose. Waits for the gripper are sped up.*

</div>

MoveIt Servo takes **velocities**. Tasks think in **poses**. This package is the controller in between: it closes the loop on the
measured pose, keeps the motion smooth, and stops when something is wrong.

<img src="docs/media/numbers.svg" width="100%" alt="100 Hz pose controller on top of MoveIt Servo; 1 mm position tolerance, 0.005 rad in orientation; 1 call switches between planning and servoing, and back; 6 states including a halt when Servo reports a fault">

<div align="center">

[What it does](#what-it-does) · [How it works](#how-it-works) · [Safety](#how-it-stays-safe) · [Limits](#limits) · [Quick start](#quick-start)

</div>

---

## What it does

<table>
<tr>
<td width="50%"><img src="docs/media/sync.webp" width="100%" alt="The arm moves in Gazebo while position and orientation errors fall to zero together"></td>
<td width="50%"><img src="docs/media/live-plots.webp" width="100%" alt="The real arm moves next to a laptop with live plots of the pose error"></td>
</tr>
<tr>
<td><b>Arrives in one piece</b><br>Position and orientation reach the target at the same moment, after about 4 s here.</td>
<td><b>Shows what it is doing</b><br>Live plots of target, pose and error, on the real arm.</td>
</tr>
</table>

---

## How it works

<img src="docs/media/how-it-works.svg" width="100%" alt="A target pose goes in. A controller at 100 hertz compares it with the current pose from TF, computes a twist, limits it and sends it to MoveIt Servo, which turns it into joint velocities for the UR5. The measured pose closes the loop.">

### Who decides what

| Question | Answered by | Because |
|---|---|---|
| Where should the gripper be? | **your node** | a camera, a marker, a keyboard, a script |
| How fast, in which direction? | **the pose controller** (P or PID) | it sees the error, 100 times a second |
| How fast may that be? | the limits | 0.3 m/s and 1 rad/s, with smooth starts and stops |
| Which joint velocities give that? | **MoveIt Servo** | it knows the arm's kinematics |

### Two ways to move, one arm

<img src="docs/media/handover.svg" width="100%" alt="move_group and Servo need different controllers. Calling set_state true deactivates the trajectory controller and activates the velocity controller; set_state false swaps them back.">

### How it stays safe

| If … | the robot … |
|---|---|
| the error grows for more than 20 cycles instead of shrinking | stops: something is pushing it, or a frame is wrong |
| Servo reports a singularity, a collision or a joint limit | stops with an error state, and says so |
| the target is lost for a moment | can be paused in place with `pause(True)` and resumed |
| it halts | sends zero velocity several times, so one lost message does not matter |

---

## Limits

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
[drone-control](https://github.com/taliyuh/drone-control) · [semantic-grasp-sort](https://github.com/taliyuh/semantic-grasp-sort) · [tiago-collision-prediction](https://github.com/taliyuh/tiago-collision-prediction) · [swarm-herding-drone](https://github.com/taliyuh/swarm-herding-drone) · [lol-match-predictor](https://github.com/taliyuh/lol-match-predictor) · [ecg-signal-analyser](https://github.com/taliyuh/ecg-signal-analyser)

</div>
