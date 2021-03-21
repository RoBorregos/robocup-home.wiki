# Docker: Usage

## Installation Requirements
**Docker**
* Install docker engine according to your operating system.

  [Docker Engine](https://docs.docker.com/engine/install/)

## Dockerfiles
All dockerfiles are under the folder docker/[ros-distro]. There is a Dockerfile per area and a general one with just the ros-distro installation.

Areas currently supporting Docker Usage:
- Speech
- Speech using GPU
- Base Control using Rviz
- Base Control using Rviz with GPU

## How to run?
A [Makefile](https://github.com/RoBorregos/Robocup-Home/blob/develop/Makefile) was created with all the necessary docker commands:

- #### Build an image
```shell
# For General Usage
make [ros-distro].build
# For Specific Area Usage
make [ros-distro].build.[area]
```
- #### Create Docker container
```shell
# For General Usage
make [ros-distro].create
# For Specific Area Usage
make [ros-distro].create.[area]
```
- #### Start container
```shell
# For General Usage
make [ros-distro].up
# For Specific Area Usage
make [ros-distro].up.[area]
```
- #### Stop container
```shell
# For General Usage
make [ros-distro].down
# For Specific Area Usage
make [ros-distro].down.[area]
```
- #### Restart container
```shell
# For General Usage
make [ros-distro].restart
# For Specific Area Usage
make [ros-distro].restart.[area]
```
- #### Show logs container
```shell
# For General Usage
make [ros-distro].logs
# For Specific Area Usage
make [ros-distro].logs.[area]
```
- #### Fires up a bash session inside container
```shell
# For General Usage
 [ros-distro].shell
# For Specific Area Usage
 [ros-distro].shell.[area]
```
- #### Remove container
```shell
# For General Usage
make [ros-distro].remove
# For Specific Area Usage
make [ros-distro].remove.[area]
```
- #### Show a list of containers
```shell
make list
```
- #### Show a list of running containers
```shell
make listUp
```

** For further reference to the commands per area, open the [Makefile](https://github.com/RoBorregos/Robocup-Home/blob/develop/Makefile) that is at the root.
