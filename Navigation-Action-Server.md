# Navigation Action Server

Implementation Design

## Overview

The Navigation Action Server provides actions to achieve specific tasks for the competition; in this design, the Navigation Module is activated by the [Main Engine](https://github.com/RoBorregos/Robocup-Home/wiki/Main-Engine-and-Parsing-Unit), which sends a request for a specific action. Then, the action server executes the needed actions with the help of the `move_base` action server.

The services provided by the navigation action servers include three different actions: **go\_to, search\_room, and approach\_goal**.

## Action Servers

Action providers have these common features:

| Valid states|Valid Headers|Valid feedback|
| --- | --- | --- |
| PENDING<br/> ACTIVE<br/> SUCCEEDED<br/> ABORTED | gt-place<br/> so-place<br/> ao-pose<br/> | from main\_engine:<br/> TODO|

### [WIP] go\_to

**Objective:** Move the robot to a certain pre-mapped point in the house.

**Functionality:**

1. Obtains a goal (in form of a string) from the main\_engine and maps it to a pre-mapped dictionary of goals.
2. If valid, it uses the MoveBaseAction to send this goal to the move\_base module, create a path, and follow it.
3. Waits for a predefined time (120 seconds) for the robot to reach or fail to reach the goal; changes state accordingly.

| Feedback | Valid goals | Involved servers |
| --- | --- | --- |
| <ul><li>**string path\_status**: Gives an idea of how far the robot is positioned from the goal</li><li>**double distance\_from\_goal**</li></ul> | kitchen<br/> restroom<br/> living\_room<br/> dinning\_room<br/> entrance bedroom |<ul><li>**Move\_base**: States if the robot has reached a certain goal in the house.</li></ul>|

**State cases:**

| Case description | State |
| --- | --- |
| Validating goal string given | PENDING |
| Robot going to the goal | ACTIVE |
| Goal reached | SUCCEEDED |
| Goal not reached within specific time frame (120 seconds) | ABORTED |
| Robot stuck: cancel action + call for recovery system | ABORTED |
| Action canceled | ABORTED |

## [WIP] search\_room

**Objective:** go around the room for the robot to be able to identify an object of interest.

**Functionality:**

1. Get instructions to search an area/room as a goal.
2. We send the goal to the get\_room\_path module to generate an array of goal points.
  1. The path is validated:
    1. All goals have to be inside the given room.
    2. All goals have to be reachable.
3. The array of goal points is sent to create a path and follow it using move\_base node.
4. The robot starts moving through the goal path.
  1. Note: The robot will rotate its neck to search for the specific object using the VisionActionServer.
  2. Depending on the feedback status of this server the robot will continue rotating or stopping if an object was found
5. Once the room search is completed, the robot will send a successful status to the Main Engine and stop in its place.
6. If not found, the robot will stop at the last goal.

| Feedback | Information needed | Involved servers |
| --- | --- | --- |
|<ul><li>**string searching\_status**: states whether the object has been found, if the object is still being searched or if the robot is stuck/unable to move. </li><li>**double percentage\_room\_traveled**: states the percentage of the room traveled</li></ul>|<ul><li>Room/goal</li><li>An array of PoseStamp coordinates (from get\_room\_path module) representing a valid map path around objects of interest (tables, fridge, counter, cupboards) or around the room.</li><li>An interruption or message which states that the object has been found.</li><li>Robot position</li><ul>|<ul><li>Nav stack: **move\_base**<ul><li>States if the robot has reached a certain goal in the room.</li></ul></li><li>Nav module: **get\_room\_path**<ul><li>Gives the room path (list of goals) for the robot to follow and search</li></ul></li><li>Nav module: **recovery\_system**<ul><li>When prompted it stops the robot&#39;s movement and makes it ask for help or direct it to a valid position.</li></ul></li>|

**State cases:**

| Case description | State |
| --- | --- |
| Validating path given | PENDING |
| Robot looking for object | ACTIVE |
| Object found | SUCCEEDED |
| Object not found | ABORTED |
| Robot stuck: cancel action + call for recovery system | ABORTED |
| Action canceled | ABORTED |

##


## approach\_goal

**Objective:** approach a visualized object to the robot&#39;s reach.

**Functionality:**

1. The service is activated.
2. The object transform is obtained.
3. A goal is calculated and validated to approach the robot to the object at its arm&#39;s reach.
4. The goal is reached.

| Feedback | Info needed | Involved servers |
| --- | --- | --- |
|<ul><li>**string approach\_status**: Tells if robot is approaching object, robot cannot approach object, or if robot could not complete the task.</li></ul>|<ul><li>The position in space or reference frame of the object, with its corresponding transform.</li></ul>|<ul><li>Object detection: **object\_position**<ul><li>Gives the position of the object, relative to the robot&#39;s base frame</li></ul></li><li>Nav stack: **move\_base**<ul><li>States if the robot has reached a certain goal in the room.</li></ul></li></ul>|

**State cases:**

| Case description | State |
| --- | --- |
| Robot is calculating and validating posible closest goal to the object. | PENDING |
| Robot is approaching the object | ACTIVE |
| Robot approached object successfully | SUCCEEDED |
| Time limit or approach exceeded | ABORTED |
| Invalid calculated goal / goal cannot be calculated = object cannot be reached | ABORTED |
| Robot stuck: cancel action + call for recovery system | ABORTED |
| Canceled action | ABORTED |

## [WIP] Action Server Algorithm
This is the actual action server algorithm that is being used, it receives a `string` and looks for its `PoseStamped` value in a JSON. For more details of the code visit the [navigation action code](https://github.com/RoBorregos/Robocup-Home/tree/develop/catkin_home/src/navigation/actions/scripts).
##
## Navigation Action Server
This action sever recives an input from the main engine with the format of `flagOfAction-Attribute`, which can be of the following types:
| Go To | Search Object | Approach Object| Cancel Goal |
| --- | --- | --- | --- |
| gt\-location | so\-roomToSearch | ao\-roomToSearch | cl\-null |

The respones are handled by the action server and then it calls an instance of the action:
```python
if action == "gt":
  self.executeGoToAction(goal_given)

elif action == "so":
  self.executeSearchRoomAction(room_to_search)

elif action == "ao":
  self.executeApproachObjectAction(room_to_search)
```
###### To see the specified class of the three actions [click here](https://github.com/RoBorregos/RoBorregos-Navigation-Testing/tree/feature/SOandAOActions/catkin_ws/src/actions/scripts/nav_actions)

After the corresponding calls have been made, the server sets the target area to approach calling an instance of the navigation stack movement node `MoveBase`
```python
def send_goal(self, goal_pose_given):
  self._goal = MoveBase()
```