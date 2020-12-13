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
> ![Nav_Diagram](./multimedia/nav/images/nav_diagram.jpg)
Navigation has four main modules:
* **[Nav Action Server](https://github.com/RoBorregos/Robocup-Home/wiki/Navigation-Action-Server)**: in charge of executing different navigation actions.
* **[Navigation Stack](http://wiki.ros.org/navigation)**: ROS packages that provide 2D navigation services.
* **[Base Control](https://github.com/RoBorregos/Robocup-Home/wiki/Base-Control)**: module in charge of calculating odometry and moving the robot's base.
* **[Map Contextualizer](https://github.com/RoBorregos/Robocup-Home/wiki/Map-Contextualizer)**: Preprocessing module for all map operations, such as goal saving, place tagging and general space characterization.
## Robot Setup
### Setting up transforms
For frame transforms between sensor streams, base frame and odometry we use a [URDF robot model](https://github.com/RoBorregos/Robocup-Home/blob/develop/catkin_home/src/navigation/robot_description/urdf/robot_description.urdf) powered by the Robot State Publisher package.
> ![Robot_model](./multimedia/nav/images/robot_model.png)
### Getting a map
We decided to use Hector Slam's mapping package because it can provide a map accurately without the need of odometry.
## [WIP] Navigation stack
The robot will run following the ROS [navigation stack guide](http://wiki.ros.org/navigation/Tutorials/RobotSetup).</br>
At the moment, we have this core transform tree implemented:
> ![Transform diagram](./multimedia/nav/images/transform_tree.jpg)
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
### Diagram
> ![Base_Control_Diagram](./multimedia/nav/images/base_control_diagram.png)

### Microcontroller
This node is in charge of processing the velocity commands, converts linear/angular velocitys into movement commands and is in charge of  executing them (hardware control). And also it is responsible of processing  all motor encoders ticks and publish them in a ros topic to process odometry in another node.

 All movement commands are implemented with a PID (proportional – integral – derivative) controller, in order to maintain the desired velocity and direction in the best possible way, regardless of any  disturbances the robot may have while moving.
#### PID controller implemented in a motor.
According to the velocity commands (m/s) received, every motor has a target revolutions per second velocity.
Each motor has its PID controller in order to constantly been changing its pwm value, always trying to mantain the input close the setpoint.
```c++
void Motor::constantSpeed(const double velocity) {
  double new_pwm_value = pwm_;
  
  pid_.compute(
    // Setpoint       //Input         //Output 0-255
    MsToRps(velocity), getActualRps(), new_pwm_value,
  );

  changePwm(new_pwm_value);
}
```
### Odometry Processing
This node receives a delta tick count from the encoder of each motor and computes all odometer data. The node processes the time it is passing to be as accurate as possible.  
#### Most relevant calculations:
```c++
//compute the velocities of each wheel
double v_w1 = (wheel1_new * dist_per_tick)/dt_front;
double v_w2 = (wheel2_new * dist_per_tick)/dt_back;
double v_w3 = (wheel3_new * dist_per_tick)/dt_back;
double v_w4 = (wheel4_new * dist_per_tick)/dt_front;

//compute the overall velocity of the robot
vx = (wheel_radius/4)*(v_w1+v_w2+v_w3+v_w4);
vy = (wheel_radius/4)*(v_w1-v_w2-v_w3+v_w4);
vth = (wheel_radius/(4*k))*(-v_w1+v_w2-v_w3+v_w4);

//compute the change in displacement
double delta_x = vx * avg_dt;
double delta_y = vy * avg_dt;
double delta_th = vth * avg_dt;

//compute the overall displacement
x = x + delta_x;
y = y + delta_y;
th = th + delta_th;
```
### Odometry Processing Simulation
Model capable to simulate the robot behavior of the `base_control` module in Rviz.  
This launch runs an extra node called encoders_simulation, simulating ticks of the encoders of the robot.
#### Run
```shell
roslaunch src/navigation/base_control/launch/test/odometry_rviz.launch
```
## References/Support links
* [RpLidar Setup and Tutorials](https://github.com/Slamtec/rplidar_ros)
* [Actionlib tutorials](http://wiki.ros.org/actionlib/Tutorials)