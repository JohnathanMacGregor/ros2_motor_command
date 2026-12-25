# ROS 2 motor commands in Python

Two Python nodes exchange velocity commands on `/motor_cmd`. The publisher generates a repeating pattern and the subscriber logs the values it receives. This lets you check message delivery without connecting a motor or simulator.

[Publisher](motor_cmd/motor_cmd_publisher.py) · [Subscriber](motor_cmd/motor_cmd_subscriber.py) · [Design notes](explanation.txt)

![ROS 2 node and topic graph](proof/rqt_graph.png)

## Command pattern

Every 0.5 seconds the publisher sends a `geometry_msgs/msg/Twist` message. The forward speed increases in five steps, then resets. The turning rate reverses sign every five messages.

| Messages in each cycle | Forward speed, linear.x (m/s) | Turning rate, angular.z (rad/s) |
| --- | --- | --- |
| 1–5 | 0.20, 0.25, 0.30, 0.35, 0.40 | +0.50 |
| 6–10 | 0.20, 0.25, 0.30, 0.35, 0.40 | −0.50 |

One full cycle takes five seconds at the nominal 2 Hz rate. The subscriber only logs the commands. The values represent requested velocities. There is no wheel-speed feedback in this example.

## Build

Use Bash with ROS 2 Humble, `colcon`, `rclpy` and `geometry_msgs` installed. The commands assume a standard Humble installation on Ubuntu. Skip the clone step if the repository is already in your workspace’s `src` directory.

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/motor_ws/src
cd ~/motor_ws/src
git clone https://github.com/JohnathanMacGregor/ros2_motor_command.git
cd ~/motor_ws
colcon build --packages-select motor_cmd
```

## Run and verify

Start the subscriber in one terminal.

```bash
source /opt/ros/humble/setup.bash
source ~/motor_ws/install/setup.bash
ros2 run motor_cmd motor_cmd_sub
```

Start the publisher in a second terminal.

```bash
source /opt/ros/humble/setup.bash
source ~/motor_ws/install/setup.bash
ros2 run motor_cmd motor_cmd_pub
```

Compare the `Publishing` and `Received` logs. Look for the speed resetting from 0.40 to 0.20 as the turning rate changes sign. A subscriber that joins late may start partway through the pattern.

To inspect the topic from a third terminal, run these commands while both nodes are active.

```bash
source /opt/ros/humble/setup.bash
ros2 topic info /motor_cmd
ros2 topic hz /motor_cmd
```

With only the two example nodes running, expect one publisher and one subscriber before starting the rate monitor. Stop each running command with Ctrl+C.
