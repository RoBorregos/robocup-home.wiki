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
> ![Nav_Diagram](https://github.com/RoBorregos/Robocup-Home/blob/nav_wiki/catkin_home/src/navigation/wiki/images/nav_diagram.png)
## Robot Setup
### Setting up transforms
For frame transforms between sensor streams, base frame and odometry we use a [URDF robot model](https://github.com/RoBorregos/Robocup-Home/blob/develop/catkin_home/src/navigation/robot_description/urdf/robot_description.urdf) powered by the Robot State Publisher package.
### Getting a map
We decided to use Hector Slam's mapping package because it can provide a map accurately without the need of odometry.
## [WIP] Navigation stack
The robot will run following the ROS [navigation stack guide](http://wiki.ros.org/navigation/Tutorials/RobotSetup).
<br>
At the moment, we have this core transform tree implemented:
> ![Transform diagram](https://github.com/RoBorregos/Robocup-Home/blob/nav_wiki/catkin_home/src/navigation/wiki/images/transform_tree.png)
### TODO: Goal Set
We still have to set an intermediate node that processes the information sent from the **Navigation Action Server** and releases the `/goal` topic.
## [WIP] Action Server Algorithm
This is the actual action server algorithm that is being used, it receives a `string` and looks for its `PoseStamped` value in a JSON. For more details of the code visit the [navigation action code](https://github.com/RoBorregos/Robocup-Home/tree/develop/catkin_home/src/navigation/actions/scripts).
##
## Navigation Action Server
```python
def __init__(self, name):
        self._action_name = name
        # Initialize Navigation Action Server
        self._as = actionlib.SimpleActionServer(self._action_name, actionlib_tutorial.msg.navServAction, execute_cb=self.execute_cb, auto_start = False)
        self._as.start()
```
## Base Control
Short description of the programming module
### [Code section title]
```c++
if(x=y){
    return "they are the same"
}else{
    return "they are different"
}
```
`
if(x=y){
    return "they are the same"
}else{
    return "they are different"
}
`
### [Code section title]
## Additional modifications and improvements
Additional modifications or things to improve.
## References/Support links
* [RpLidar Setup and Tutorials](https://github.com/Slamtec/rplidar_ros)
* [Actionlib tutorials](http://wiki.ros.org/actionlib/Tutorials)