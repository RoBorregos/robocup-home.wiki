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
make [ros-distro].build
make [ros-distro].build.[area]
```
- #### Create Docker container
```shell
make [ros-distro].create
make [ros-distro].create.[area]
```
- #### Start container
```shell
make [ros-distro].up
make [ros-distro].up.[area]
```
- #### Stop container
```shell
make [ros-distro].down
make [ros-distro].down.[area]
```
- #### Restart container
```shell
make [ros-distro].restart
make [ros-distro].restart.[area]
```
- #### Show logs container
```shell
make [ros-distro].logs
make [ros-distro].logs.[area]
```
- #### Fires up a bash session inside container
```shell
make [ros-distro].shell
make [ros-distro].shell.[area]
```
- #### Remove container
```shell
make [ros-distro].remove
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
