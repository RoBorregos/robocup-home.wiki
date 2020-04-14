## Overview
The main engine is in charge of administering the tasks performed by the robot. This involves contacting the action servers exposed by the navigation stack, object detection module and the arm component. When monitoring the tasks, the main engine is responsible for the interactions between the tasks performed, the current state of the tasks and giving feedback to the user if an error is triggered or a task is skipped. A new task is triggered via the **parser** when the user submits a voice command.

## Reading this page
_Italics_ will be used when talking about a file, script or package found in the repository <br>
**Bold** will be used when talking about a function, class or component found in the code. 

## Tech used
Python 2.17 , actionlib 

## Components
* action_manager 
* Action class

### action_manager
The action manager receives an action message defined in the _intercom.action_selector_cmd_ file with the following structure:

```c++
Header header
string intent
string action_client_binded
string args 
```

When the message is received  a new action is created (see Action class), and added to the queue:
```python
new_action = Action(msg.intent,
                            msg.action_client_binded, msg.args)
        self.lastActionReceived = new_action       
        ##Stop Action
        if(new_action.id=="stop"):
            self.stop_everything()
            return
        if(len(self.action_queue)==0):
            self.trigger_new_action(new_action)
        #Add it to the queue (doesn't matter if it was triggered or not)
        self.action_queue.append(new_action)
```
The only exception is the *stop* action which is immediately triggered with absolute priority over anything else, to ensure the safety of the users interacting with the robot.

## Installation Requirements
## Additional modifications and improvements
Additional modifications or things to improve.
## References/Support links
Tutorials you followed, links to git