# Navigation
## Actual State Overview
Navigation is still in the process of being interconnected to the main engine and the base control unit.
## Requirements
* [Hardware Requirements](http://wiki.ros.org/navigation#Hardware_Requirements)
* **Tech used**: ROS, Arduino, RpLidar A1, BNO055, Python, C++
## ROS Package dependencies
* [RPLidar ROS package](http://wiki.ros.org/rplidar)
* [ROS Navigation Stack](http://wiki.ros.org/navigation)
* [Hector SLAM](http://wiki.ros.org/hector_slam)
* [Robot State Publisher](http://wiki.ros.org/robot_state_publisher)
* [ROS Serial for Arduino](http://wiki.ros.org/rosserial_arduino)
## Navigation diagram
> ![Nav_Diagram](./multimedia/nav/images/nav_diagram.png)

Navigation has four main modules:
* **[Nav Action Server](https://github.com/RoBorregos/Robocup-Home/wiki/Navigation-Action-Server)**: in charge of executing different navigation actions.
* **[Navigation Stack](http://wiki.ros.org/navigation)**: ROS packages that provide 2D navigation services.
* **[Base Control](https://github.com/RoBorregos/Robocup-Home/wiki/Base-Control)**: module in charge of calculating odometry and moving the robot's base.
* **[Map Contextualizer](https://github.com/RoBorregos/Robocup-Home/wiki/Map-Contextualizer)**: Preprocessing module that executes goal saving, place tagging and general space characterization for further navigation operations made by the action server.
## Robot Setup
### Setting up transforms
For frame transforms between sensor streams, base frame and odometry we use a [URDF robot model](https://github.com/RoBorregos/Robocup-Home/blob/develop/catkin_home/src/navigation/robot_description/urdf/robot_description.urdf) powered by the Robot State Publisher package.
> ![Robot_model](./multimedia/nav/images/robot_model.png)
### Getting a map
We decided to use Hector Slam's mapping package because it can provide a map accurately without the need of odometry.

To start mapping run:
```shell
roslaunch nav_main launch_mapping.launch
```

## Navigation stack config
The robot will run following the ROS [navigation stack guide](http://wiki.ros.org/navigation/Tutorials/RobotSetup).</br>
At the moment, we have this core transform tree implemented:
> ![Transform diagram](./multimedia/nav/images/transform_tree.jpg)
### Goal Set
The **Navigation Action Server** is in charge of providing the `/goal` topic, according to the action requested by the [Main Engine](https://github.com/RoBorregos/Robocup-Home/wiki/Main-Engine-and-Parsing-Unit).
Goals are generated with the preprocessing of the map, by the **Map Contextualizer Module**.

## Further improvements and implementations
**Collision avoidance** is a problem we've attacked by increasing the inflation radius of the robot in the Nav Stack params; nevertheless, smarter choices should be made to create an automatic recovery behavior system that knows how to act accordingly.

## References/Support links
* [RpLidar Setup and Tutorials](https://github.com/Slamtec/rplidar_ros)