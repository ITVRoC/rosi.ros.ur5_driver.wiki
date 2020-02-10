This wiki provides a guide for ROS Universal Robots manipulator driver for operation, control, and calibration. It supports different models of the brand, such as ur3, ur5, ur10, ur3e, ur5e, and ur10e.

All information can be checked [here](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/).
## Package content

* **controller_stopper** : A small external tool that stops and restarts ros-controllers based on the robot's state. This can be helpful when the robot is in a state where it won't accept commands sent from ROS.
* **ur_calibration**: Package around extracting and converting a robot's factory calibration information to make it usable by the robot_description.
* **ur_controllers**: Controllers introduced with this driver, such as speed-scaling-aware controllers.
* **ur_robot_driver**: The actual driver package.

## Installation Setup

This driver requires a system setup with ROS. It is recommended to use Ubuntu 18.04 with ROS melodic, however using Ubuntu 16.04 with ROS kinetic should also work.

To make sure that robot control isn't affected by system latencies, it is highly recommended to use a real-time kernel with the system. See the [real-time setup guide](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/real_time.md) on information how to set this up.


### Prepare the Robot

For using the ur_robot_driver with a real robot you need to install the externalcontrol-1.0.urcap which can be found inside the resources folder of this driver.

Note: For installing this URCap a minimal PolyScope version of 3.7 or 5.1 (in case of e-Series) is necessary.

To install PolyScope, enter [here](https://www.universal-robots.com/download/?option=54393#section16632) and download URSIM 3.10. (must use java 8-jdk to install) then follow the instructions presented on the link

**CAUTION**
After PolyScope installation all ros version will be removed, so you have to install ir again.

For installing the necessary URCap and creating a program, please see the individual tutorials on how to [setup a CB3 robot](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/install_urcap_cb3.md) or how to [setup an e-Series robot](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/install_urcap_e_series.md).

To setup the tool communication on an e-Series robot, please consider the tool communication [setup guide](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/setup_tool_communication.md).

### Prepare the ROS PC

For using the driver make sure it is installed (either by the debian package or built from source inside a catkin workspace).

**Building**
```
# source global ros
$ source /opt/ros/<your_ros_version>/setup.bash

# create a catkin workspace
$ mkdir -p catkin_ws/src && cd catkin_ws

# clone the driver
$ git clone https://github.com/UniversalRobots/Universal_Robots_ROS_Driver.git src/Universal_Robots_ROS_Driver

# clone fork of the description to use the calibration feature
$ git clone -b calibration_devel https://github.com/fmauch/universal_robot.git src/fmauch_universal_robot

# install dependencies
$ sudo apt update -qq
$ rosdep update
$ rosdep install --from-path src --ignore-src -y

# build the workspace
$ catkin_make

# activate the workspace (ie: source it)
$ source devel/setup.bash
```
**Extract calibration information**

Each UR robot is calibrated inside the factory giving exact forward and inverse kinematics. To also make use of this in ROS, you first have to extract the calibration information from the robot.

Though this step is not necessary to control the robot using this driver, it is highly recommended to do so, as otherwise end-effector positions might be off in the magnitude of centimeters.

For this, there exists a helper script:
```
$ roslaunch ur_calibration calibration_correction.launch \
  robot_ip:=<robot_ip> target_filename:="${HOME}/my_robot_calibration.yaml"
```
For the parameter `robot_ip` insert the IP address on which the ROS pc can reach the robot. As `target_filename` provide an absolute path where the result will be saved to.

We recommend keeping calibrations for all robots in your organization in a common package. See the [ur_callibration](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/tree/master/ur_calibration). section.

**Quick start**

Once the driver is built and the externalcontrol URCap is installed and running on the robot, you are good to go ahead starting the driver. (Note: We do recommend, though, to calibrate your robot first.)

To actually start the robot driver use one of the existing launch files

`$ roslaunch ur_robot_driver <robot_type>_bringup.launch robot_ip:=192.168.56.101`

where <robot_type> is one of ur3, ur5, ur10, ur3e, ur5e, ur10e. Note that in this example we load the calibration parameters for the robot "ur10_example".

If you calibrated your robot before, pass that calibration to the launch file:
```
$ roslaunch ur_robot_driver <robot_type>_bringup.launch robot_ip:=192.168.56.101 \
  kinematics_config:=$(rospack find ur_calibration)/etc/ur10_example_calibration.yaml
```
If the parameters in that file don't match the ones reported from the robot, the driver will output an error during startup, but will remain usable.

For more information on the launch file's parameters see its own documentation.

Once the robot driver is started, load the previously generated program on the robot panel and execute it. From that moment on the robot is fully functional. You can make use of the pause function or even stop the program. Simply press the play button again and the ROS driver will reconnect.

To control the robot using ROS, use the action server on

`/scaled_pos_traj_controller/follow_joint_trajectory`

Use this with any client interface such as [MoveIt!](https://moveit.ros.org/) or simply the rqt_joint_trajectory_controller gui:

`rosrun rqt_joint_trajectory_controller rqt_joint_trajectory_controller`

#adicionar informações dos parâmetros utilizados e tambémdos tópicos criados
