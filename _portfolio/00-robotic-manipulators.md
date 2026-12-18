---
title: "Robotic manipulators: pick-and-place, robot cell design and collaborative arm simulation"
excerpt: "Mitsubishi RV-2AJ pick-and-place with conveyor and colour sensor (CIROS), KUKA KR Quantec robot cell (FlexSim) and Franka Emika Panda in ROS/Gazebo.<br/><img src='/images/projects/manip-r_final.jpg' width='420'>"
collection: portfolio
permalink: /portfolio/robotic-manipulators/
---

📄 [Download the 3-page showcase (PDF)](/files/Robotic_Manipulators_Showcase_Karen_Torres.pdf)

## 1. Pick-and-place with an industrial arm (Mitsubishi RV-2AJ, CIROS)
*Lab practice, Flexible Manufacturing Systems, ESPOL, 2022.*

A simulated cell where a Mitsubishi RV-2AJ arm picks parts from a conveyor belt and sorts and stacks them by colour (red, green, blue) using a colour sensor. I connected the robot's inputs and outputs to the conveyor, the two part feeders and the sensor, and wrote the program in MELFA BASIC. Each new part is placed one level higher on its stack; with the arm's reach, up to 4 parts per colour can be stacked.

![Cell concept](/images/projects/manip-r_process.jpg){: width="58%"} ![I/O wiring](/images/projects/manip-r_io.jpg){: width="38%"}

![Simulation at start](/images/projects/manip-r_start.jpg){: width="48%"} ![Parts stacked by colour](/images/projects/manip-r_final.jpg){: width="48%"}

```
250 SELECT M_IN(5) AND M_IN(6) AND M_IN(7)
260 CASE M_IN(5)=1
280 PDOWN_R=PDOWN_R+29
320 MVS P1
330 HCLOSE 1
370 MOV P5
390 MVS P2, -PDOWN_R
400 HOPEN 1
```
*Excerpt: red part, picked from the conveyor and placed on the red stack.*

## 2. Robot cell design with a KUKA arm (FlexSim)
*Course project, Flexible Manufacturing Systems, team of three.*

We visited a cable factory in Ecuador, mapped its packaging line and modelled a robot-centred cell in which a KUKA KR Quantec arm takes over a manual step: picking up each cable reel, adding the label and tape, and passing it to the sealing machine. In simulation, the robotic line produced about 13% more reels per day, with the investment recovered in about two years. [Project video](https://youtu.be/tjZmUPMd0J0)

![Proposed process](/images/projects/manip-m_process.jpg){: width="48%"} ![Packaging line in FlexSim](/images/projects/manip-m_line.jpg){: width="48%"}

![Robot cell](/images/projects/manip-m_cell.jpg){: width="48%"} ![Robot vs operator](/images/projects/manip-m_compare.jpg){: width="48%"}

![Joint speeds and accelerations](/images/projects/manip-m_joints.jpg){: width="40%"} ![Load and unload times](/images/projects/manip-m_task.jpg){: width="40%"}

## 3. Collaborative arm in ROS/Gazebo (Franka Emika Panda)
*Course workshop, Mobile and Articulated Robots.*

I moved a 7-joint Franka Emika Panda in Gazebo by sending joint trajectories through ROS, one joint at a time, to find each joint's working range and see what happens when a command takes the arm to an unreachable pose.

![Panda in Gazebo](/images/projects/manip-p_1.jpg){: width="48%"} ![Joint-range test](/images/projects/manip-p_2.jpg){: width="48%"}

![Joint trajectory from the terminal](/images/projects/manip-p_4.jpg){: width="48%"} ![Joint command and pose](/images/projects/manip-p_5.jpg){: width="48%"}

## Next step
During my studies I was introduced to an ABB IRB 2600 industrial arm, programmed with RobotStudio and the FlexPendant. Gaining hands-on experience with real industrial and collaborative arms is one of my main goals for my PhD.
