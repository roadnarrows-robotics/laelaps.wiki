# Host Software Installation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>

**Target: Laelaps Networked Host**

While the Laelaps software may be executed entirely on the embedded computer
module (COM) of the Laelaps platform, it is  recommended that users interface
with the robot through a Host Computer. This page provides detailed
configuration and installation instructions for the Laelaps ROS interface
on a development host machine.

The Laelaps ROS packages have been tested and are supported under the following
host architectures:

**Architecture** | **Processor** | **OS** | **Description**
  ------------   |   ---------   |  ----  |   -----------
amd64 | x86_64 | 64-bit Ubuntu 14.04 Trusty | Intel/AMD compatible 64-bit processors
armhf | armv7 | 32-bit Ubuntu 14.04 Trusty | 32-bit Cortex A15/A7 compatible processors

Effective use of the Laelaps software requires a working knowledge of Linux
and the BASH command line. If you're new to Linux, git/github, or the BASH
command line, visit these pages first to get your bearings: 

* [Setup Git](https://help.github.com/articles/set-up-git)
* [linuxcommand.org](http://www.linuxcommand.org/)

**&#8658; Note:** Per each Laelaps host target, the following (subset)
of installation instructions must be performed once.</b>

## Prerequisites
* Computer with x86_64 (amd64) or armv7 (armhf) compatible processors.
* Installation requires host to have network connectivity and DNS services.

## &#9654; 1. Install Ubuntu
The latest Ubuntu LTS release can be found here:
  * [Ubuntu Latest](http://www.ubuntu.com/download/desktop) - (be sure to install the 64-bit version!)

Old Ubuntu LTS releases can be found here:
  * [Old Ubuntu Releases](http://old-releases.ubuntu.com/releases)

## &#9654; 2. Install ROS
**Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [ROS-Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)

Some additional ROS packages:
* ROS control-msgs package
``` bash 
sudo apt-get install ros-indigo-control-msgs
```

* Don't forget to run rosdep...
```bash
sudo rosdep init
rosdep update
```

* Finally, source the ROS configuration files:
``` bash 
source /opt/ros/indigo/setup.bash
```
**Recommended**: If you want the ROS setup.bash script to be sourced
automatically whenever a new terrminal is opened, add the previous command to
the end of your .bashrc.
``` bash
echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
```
**Before moving on, please follow some of the [ROS Tutorials](http://www.ros.org/wiki/ROS/Tutorials).**

### &#9654; 3. Install RoadNarrows SDK Dependencies
RoadNarrows maintains a debian package repository for our core software
libraries. 

Setup keys.
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

Add the RoadNarrows repository to your list of apt-get sources

##### &#10143; 3.1 Stable

``` bash
sudo sh -c "echo 'deb [arch=amd64] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

##### &#10143; 3.2 Unstable

``` bash
sudo sh -c "echo 'deb [arch=amd64] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```
#### Apt Update and Install

Update the apt cache
``` bash
sudo apt-get update
```

Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-laelaps-dev rnr-peripherals-dev
```

Also install the python-imaging libraries for GUI support.
```bash
sudo apt-get install python-imaging python-imaging-tk
```

Finally - You are ready to install the Laelaps ROS packages!!!

### &#9654; 4. Installing the Laelaps ROS packages
We recommend overlaying the Laelaps ROS packages on your existing ROS installation using a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/)).

Create a directory for your catkin workspace (for example in your home
directory)
``` bash
mkdir -p ~/catkin_rnr/indigo/src
```

Initialize the catkin workspace
``` bash
cd ~/catkin_rnr/indigo/src
catkin_init_workspace
```

Clone the required Laelaps ROS packages inside the catkin_rnr/src directory.
These branches should match the branches on the target Laelaps robot.

For the unstable master branch:
``` bash
cd ~/catkin_rnr/indigo/src
git clone https://github.com/roadnarrows-robotics/laelaps
git clone https://github.com/roadnarrows-robotics/peripherals
git clone https://github.com/ros-industrial/industrial_core --branch indigo-devel
git clone https://github.com/bosch-ros-pkg/usb_cam
```

Build the Laelaps ROS packages:
``` bash
cd ~/catkin_rnr/indigo
catkin_make
```

Source devel/setup.bash to add this workspace to your ROS search paths:
``` bash
source ~/catkin_rnr/indigo/devel/setup.bash
```

**Recommended:** If you want the setup.bash script to be sourced automatically
whenever a new terrminal is opened, add the previous command to the end of your
.bashrc.
``` bash
echo "source ~/catkin_rnr/indigo/devel/setup.bash" >> ~/.bashrc
```

Or copy-paste the following shell snippet to the bottom of your .bashrc:
``` bash
# ROS environment
ros_base=/opt/ros/indigo
ros_ws=~/catkin_rnr/indigo
if [[ -f ${ros_ws}/devel/setup.bash ]]
then
  source ${ros_ws}/devel/setup.bash
elif [[ -f ${ros_base}/setup.bash ]]
then
  source ${ros_base}/setup.bash
fi
unset ros_base ros_ws
```

### &#9654; 5. Optional Packages
#### GStreamer
Laelaps End Effector camera (EECam) default video access uses GStreamer.
GStreamer is a library for constructing mult-media compones, including video
streaming across a network.
(See [GStreamer](http://gstreamer.freedesktop.org/).)

Install the GStreamer requisites:
```bash
sudo apt-get install gstreamer1.0
```

### &#9654; 6. Perform an Installation Sanity Check
At this point, the Laelaps ROS packages should be installed, and your system
should be configured. To verify, please run the laelaps_control sanity check
procedures.

#### Verify Basic ROS 
Start the ROS master in a separate window:
``` bash
roscore
```

Now run the following node. A graphical user interface should pop-up.
It will not connect to a real Laelaps, so no state information is displayed.
But the GUI should be displayed after connected with ``roscore`` services.
```bash
rosrun laelaps_control hek_panel
```

Now kill (CTRL-C) both ``roscore`` and ``hek_panel``.

#### Verify ROS Connectivity With Laelaps
For any ROS node to run, the ROS master must be running.
Each Laelaps is its own ROS master. The environmental variable
**ROS_MASTER_URI** points to desired ROS master.
Note the Laelaps is assumed to be connected to the LAN/WAN and has the host
name laelaps.
``` bash
export ROS_MASTER_URI="http://laelaps:11311"
```
Now rerun the hek_panel and it should automatically connect to the Laelaps and provide active state data and control operations.
```bash
rosrun laelaps_control hek_panel
```
