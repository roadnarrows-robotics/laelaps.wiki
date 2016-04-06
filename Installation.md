# Laelaps Software Installation Guide
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#9112; [**Robot Software Installation**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_install_robot)<br>
&#9112; [**Robot Software Update**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_update_robot)<br>
&#9112; [**Host Software Installation**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_install_host)<br>
&#9112; [**Host Software Update**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_update_host)<br>

Laelaps software installation and update guides.

## &#9762; Repository Purgatory
**For robots shipped between January 2015 and April 2016 the official ROS and
RoadNarrows SDK repositories have moved and, therefore, re-installation is
required. Please execute the one-time steps at:**
[**re-install**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_reinstall).

## Background
There are two sets of software specifically developed by RoadNarrows Robotics
for Laelaps - RoadNarrows SDK and ROS packages.
Moreover, since the Laelaps works optimally in a networked 
environment, RoadNarrows Robotics supports two targets. All must be kept in
sync for proper operation.

### Software Matrix
**Target** | **Software**
  ------   |  -----------
Laelaps Embedded Robot | RoadNarrows SDK Packages<br>RoadNarrows ROS Packages
Laelaps Networked Host | RoadNarrows SDK Packages<br>RoadNarrows ROS Packages

### RoadNarrows SDK Packages
The RoadNarrows Software Development Kits are development packages
comprising of binaries, headers, and configuration files.
For the Laelaps, the SDKs provided the real-time robotic framework and
are independent of ROS.
For designers, the SDKs provide a standardize way to develop applications.
The interfaces are open and have on-line documentions at
[TBD](http://roadnarrows.com).
Depending on the SDK, the source may or may not be open.
The SDKs are updated via the <em>'apt-get'</em> Linux mechanism.

### RoadNarrows ROS Packages
The RoadNarrows Robot Operating System packages are open-source software
specifically designed to make the Laelaps ROS compliant.
These packages are updated via the <em>'git pull'</em> and
<em>'catkin_make'</em> mechanisms.

### The Division of Labor
The Laelaps software spans both the Laelaps embedded robot and the
networked client Linux host platforms. Laelaps works optimally when the
target functions are allocated to the real-time control of the robot, while the
hosts provide user interfaces and high-level functions such as motion planning
and vision processing. The targets:
* Laelaps Embedded Robot
* Laelaps Networked Hosts
