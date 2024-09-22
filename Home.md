# Welcome to the Humanoid-2024 wiki!

Navigate to any of the pages on the right to learn about specific aspects of the codebase.


# Software Team
* Anthony Tan
* Antoine Dangeard
* Elie Abdo
* Felipe Potenza

# Electrical Team
* Vincent Boucher
* Martin Nguyen

# Mechanical Team
* Wadih Al Helou
* Alistair Xhayet

# Software Architecture
![image](https://github.com/mcgill-robotics/Humanoid-2024/assets/83185972/d63a5c01-8a85-46ed-b48a-7d6b74ee2f87)

# Sim
Hosted on [GitLab](https://gitlab.cs.mcgill.ca/adange8/Humanoid-Unity-Sim)\


```
rosrun rosserial_python serial_node.py /dev/ttyACM0

rostopic pub -1 /servosCommand humanoid_msgs/ServoCommand "{
  right_shoulder_pitch: 30.0,
  right_shoulder_roll: 45.0,
  right_elbow: 60.0,
  left_shoulder_pitch: 30.0,
  left_shoulder_roll: 45.0,
  left_elbow: 60.0,
  left_hip_roll: 15.0,
  left_hip_pitch: 20.0,
  left_knee: 25.0,
  right_hip_roll: 15.0,
  right_hip_pitch: 20.0,
  right_knee: 25.0
}"
```


