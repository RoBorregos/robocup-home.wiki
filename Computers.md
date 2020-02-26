# Computers
There are three computers where the system is going to be run. Here is some information about each of them; more specific and critical information is on the drive.

## Computers
* Pev
* Epia
* Jetson

## Running ROS on multiple machines
Tutorial is at the ROS [website](http://wiki.ros.org/ROS/Tutorials/MultipleMachines). The requirements are to have all computers in the same network, all ports available, and the IP of everyone. There isn't any configuration or adjustment beforehand, you can decide in any moment to use 1, 2, 3, etc. number of machines. The terminal variables (i.e. using [export](https://askubuntu.com/questions/58814/how-do-i-add-environment-variables)) are needed before running a node and for each terminal. 

**Master**
* It does not need to set any variable: `MASTER_URI` nor `ROS_IP`.
* Only to run `ROSCORE`.

**No masters**
* To not run `ROSCORE`.
* Set terminal variable `ROS_MASTER_URI` with the master's ip or hostname with the port 11311, i.e.: `http://master_host:11311` or  `http://ip.ma.st.er:11311`

**Publishers/talkers**
* Also needs to set variable `ROS_IP` of that computer, i.e.: `its.own.i.p` or `its_hostname`.

**Susbcribers/listeners**
* Doesn't need anything else.

_Notes_:
* This doesn't seem to work with VM, because others can't even ping it.