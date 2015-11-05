## Overview
<b>Per each Laelaps host platform, the following installation instructions must be performed once.</b>

While the Laelaps software may be executed entirely on the embedded computer module (COM) in the Laelaps platform, it is  recommended that users interface with the robot through a Host Computer. This page provides detailed configuration and installation instructions for the Laelaps ROS interface on a development host machine.

The Laelaps ROS packages are supported under Ubuntu Linux 14.04 (64 bit). Effective use of the Laelaps software requires a working knowledge of Linux and the BASH command line. If you're new to Linux, git/github, or the BASH command line - visit these pages first to get your bearings: 

* [Setup Git](https://help.github.com/articles/set-up-git)
* [linuxcommand.org](http://www.linuxcommand.org/)

### &#9654; Step One: Install Ubuntu 14.04 (64-Bit)
**Instructions for installing Ubuntu 14.04 (Long Term Support LTS) 64-Bit can be found here:**
  * [http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop) - (be sure to install the 64 bit version!)

### &#9654; Step Two: Install ROS
**&#8658; Note:**
For Laelaps versions &le; 2.0, ROS Indigo must be installed.

**Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [http://www.ros.org/wiki/indigo/Installation/Ubuntu](http://www.ros.org/wiki/indigo/Installation/Ubuntu)

Be sure to install additional utilities for the new _catkin_ build system...
``` bash 
sudo apt-get install python-wstool
```

... and the ROS [_MoveIt!_](http://moveit.ros.org/wiki/MoveIt!) motion planning framework...
``` bash 
sudo apt-get install ros-indigo-moveit-full ros-indigo-robot-model-visualization
```

... _and_ the control-msgs package
``` bash 
sudo apt-get install ros-indigo-control-msgs
```

... don't forget to run rosdep...
```bash
sudo rosdep init
rosdep update
```

... and finally, source the ROS configuration files:
``` bash 
source /opt/ros/indigo/setup.bash
```

**Recommended**: If you want the ROS setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
```
**Before moving on, please follow some of the [ROS Tutorials](http://www.ros.org/wiki/ROS/Tutorials).**

### &#9654; Step Three: Install RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. 

Add the RoadNarrows GPG public key using "apt-key add"
```bash
wget -O - http://roadnarrows.com/packages.roadnarrows.key | sudo apt-key add -
```

Add the RoadNarrows repository to your list of apt-get sources
``` bash
sudo sh -c "echo 'deb [arch=amd64] http://roadnarrows.com/distro/apt trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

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

<!---
The next two sub-steps will be automated in the future. But for now require manual execution.

Download and install the dynamic linker configuration file and update the system cache.
``` bash
sudo wget -P /etc/ld.so.conf.d http://roadnarrows.com/distro/extras/rnr.conf
sudo ldconfig
```

Download and install the rnr-config.cmake file. This file informs RoadNarrows ROS packages where the RoadNarrows system libraries reside.
```bash
sudo wget -P /usr/local/lib/cmake/rnr http://roadnarrows.com/distro/extras/rnr-config.cmake
```
-->

Finally - You are ready to install the Laelaps ROS packages!!!

### &#9654; Step Four: Installing the Laelaps ROS packages
We recommend overlaying the Laelaps ROS packages on your existing ROS installation using a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/)).

Create a directory for your catkin workspace (for example in your home
directory)
``` bash
mkdir -p ~/catkin_rnr/src
```

Initialize the catkin workspace
``` bash
cd ~/catkin_rnr/src
catkin_init_workspace
```

Clone the required ROS packages inside the catkin_rnr/src directory
``` bash
git clone http://github.com/roadnarrows-robotics/laelaps 
git clone http://github.com/roadnarrows-robotics/peripherals
git clone https://github.com/ros-industrial/industrial_core --branch indigo-devel
```

Build the Laelaps ROS packages:
``` bash
cd ~/catkin_rnr
catkin_make
```

Source devel/setup.bash to add this workspace to your ROS search paths:
``` bash
source ~/catkin_rnr/devel/setup.bash
```

**Recommended:** If you want the RoadNarrows setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
echo "source ~/catkin_rnr/devel/setup.bash" >> ~/.bashrc
```

Or copy-paste the following shell snippet to the bottom of your .bashrc:
``` bash
# ROS environment
ros_base=/opt/ros/indigo
ros_ws=~/catkin_rnr
if [[ -f ${ros_ws}/devel/setup.bash ]]
then
  source ${ros_ws}/devel/setup.bash
elif [[ -f ${ros_base}/setup.bash ]]
then
  source ${ros_base}/setup.bash
fi
unset ros_base ros_ws
```

### &#9654; Step Five: Optional Packages
#### GStreamer
Laelaps camera  default video access uses GStreamer.
GStreamer is a library for constructing mult-media compones, including video
streaming across a network.
(See [GStreamer](http://gstreamer.freedesktop.org/).)

Install the GStreamer requisites:
```bash
sudo apt-get install libgstreamer0.10-dev
sudo apt-get install libgstreamer-plugins-base0.10-dev
sudo apt-get install gstreamer0.10-tools
sudo apt-get install gstreamer-dbus-media-service
sudo apt-get install gstreamer0.10-ffmpeg
sudo apt-get install gstreamer0.10-plugins-base
sudo apt-get install gstreamer0.10-plugins-good
```

### &#9654; Step Six: Perform an Installation Sanity Check
At this point, the Laelaps ROS packages should be installed, and your system
should be configured. To verify, please run the hekateros_control sanity check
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
rosrun laelaps_control laelaps_panel
```

Now kill (CTRL-C) both ``roscore`` and ``laelaps_panel``.

#### Verify ROS Connectivity With Laelaps
For any ROS node to run, the ROS master must be running.
Each Laelaps is its own ROS master. The environmental variable
**ROS_MASTER_URI** points to desired ROS master.
Note the Laelaps is assumed to be connected to the LAN/WAN and has host name
laelaps.
``` bash
export ROS_MASTER_URI="http://laelaps:11311"
```
Now rerun the laelaps_panel and it should automatically connect to the Laelaps and provide active state data and control operations.
```bash
rosrun laelaps_control laelaps_panel
```
