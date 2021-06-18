# Actual State Overview
The system architecture has been redesigned to use topics, ations and services as needed by the specific module's functionality.

<img src='./multimedia/systemArchitecture/systemarchitecture.jpg' width="700"/>

System transform tree looks as the following:
<img src='./multimedia/systemArchitecture/systemtransforms.jpg' width="700"/>

# Modules
## Natural Language Understanding (NLU)

This module is in charge of HRI via speech to text, following predefined stories/forms/conversations according to the challenge.

Inputs (text):
* Commands (stop, go to)
* Conversation flow

Output (robot actions):
* say action (response)
* general action

Process:
1. NLU (RASA) receives starting intent that triggers specific forms
  * Ex. “Please get name of person”
2. Form is executed and action server sends actions to main engine module.

Note: Each time an utterance is generated a say action must be sent to the parser/main engine via HTTP-Request.

## Object recognition

The object recognition module consists of a constant flow of data via ROS topic.
In general, this module only needs to keep track of specific objects (position and orientation).

System proposal:
* Feedback: Publisher node
* Personalization: define specific objects that want to be tracked (via Topic)

Functionalities:
* Object detection
* Object identification
  * Position
  * Pose
* Manipulation
  * Arm coordination according to object pose

| Message/Topic name | Data                                                            |
|--------------------|-----------------------------------------------------------------|
| /objects_detected  | Array<ObjectDetected> objects                                   |
| ObjectDetected     | <ul><li>geometry_msgs/Pose object_pose</li><li>string id objname_#</li><li>bool in_view</li></ul>|

## Person recognition
The object recognition module consists of a constant flow of data via ROS topic.
In general, this module only needs to keep track of people identified (position and orientation) and assign them IDs and characteristics.

Functionalities:
* Recognize pose
  * Position of person in space
* Person identification
  * Face identification
  * Characteristic identification
    * Clothes
    * Height
    * Age
    * Gender
    * Face
    * Skin color
    * Complexion

| Message/Topic name | Data                                                            |
|--------------------|-----------------------------------------------------------------|
| /people_detected  | Array<Person> people                                   |
| Person     | <ul><li>geometry_msgs/Pose person_pose</li><li>string id personName_#</li><li>int32 id</li><li>string[] clothes</li><li>int32 heigh</li><li>string age</li><li>string name</li><li>bool inview</li></ul>|

## Mechanism Control [WIP]
In charge of executing the arm and elevator mechanism control actions; controlled as action servers.
Functionalities:
* Move elevator to certain position
* Position and rotate the TCP

| Action      | Description                                                       |
|-------------|-------------------------------------------------------------------|
| grab_object | Move arm towards the object in a certain position for grabbing.   |
| lift_object | Lift grabbed the object and secure it inside the robot's equilibrium. |

### Action Servers [TODO]

## Navigation
In charge of executing the navigation actions; controlled with an action server.
Functionalities:
* Go to defined position
* Navigate through a specified room
* Approach certain position

To see a more detailed description please visit the [Navigation Action Server](https://github.com/RoBorregos/Robocup-Home/wiki/Navigation-Action-Server#navigation-action-server) wiki page.

# More information
* [Data flow design](https://docs.google.com/presentation/d/14AsVxWh_kIQTLQDB9P7lw8inF6sPDWjgiBHzp9jtQ-s/edit#slide=id.gd9b7758b88_0_5)


