# Navigation
## Actual State Overview
The robot will run following the ROS [navigation stack](http://wiki.ros.org/navigation).
## Requirements
* [Hardware Requirements](http://wiki.ros.org/navigation#Hardware_Requirements)
* [ROS Navigation Stack](https://github.com/ros-planning/navigation)
### Program Structure
> ![Si no se ve ir al link](https://drive.google.com/uc?id=1vq0oMBq2MWCH23EIM4ZcqgRqoRiQq8m8)
https://docs.google.com/drawings/d/14l0lGAiWOgWu8nEm3SzZ3omyRbF2lD989_k5qUHXpCE/edit?usp=sharing
## Tech used
Arduino, RpLidar A1, BNO055, Python, C++
## Control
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
## Logic Algorithm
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
## [WIP] Action Server Algorithm
This is the actual action server algorithm that is being used, it receives a `string` and looks for its `PoseStamped` value in a JSON. For more details of the code visit the [navigation action code](https://github.com/RoBorregos/Robocup-Home/tree/new_navigation/catkin_home/src/nav/actions/src).
### Navigation Action Server
```python
def __init__(self, name):
        self._action_name = name
        # Initialize Navigation Action Server
        self._as = actionlib.SimpleActionServer(self._action_name, actionlib_tutorial.msg.navServAction, execute_cb=self.execute_cb, auto_start = False)
        self._as.start()
```
## Instalation Requirements
## Additional modifications and improvements
Additional modifications or things to improve.
## References/Support links
Tutorials you followed, links to git