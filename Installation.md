# Overview
Laelaps software installation and update guides.

### Contents
* [**Target Update Guide**](https://github.com/roadnarrows-robotics/laelaps/wiki/Target-Update-Guide)
* [**Host Installation Guide**](https://github.com/roadnarrows-robotics/laelaps/wiki/Host-Installation-Guide)
* [**Host Update Guide**](https://github.com/roadnarrows-robotics/laelaps/wiki/Host-Update-Guide)

## Background
There are two sets of software specifically developed by RoadNarrows Robotics
for Laelaps. Both must be kept in sync.

#### RoadNarrows System SDK Packages
The RoadNarrows System Software Development Kits are development packages
comprising of binaries, headers, and configuration files.
For the Laelaps, the SDKs provided the real-time robotic framework.
For designers, the SDKs provide a standardize way to develop applications.
The interfaces are open and are documented on line at
[RoadNarrows Distro](http://roadnarrows.com/distro).
Depending on the SDK, the source may or may not be open.
The SDKs are updated via the <em>'apt-get'</em> Linux mechanism.

#### RoadNarrows ROS Packages
The RoadNarrows Robot Operating System packages are open-source software
specifically designed to make the Laelaps ROS compliant.
These packages are updated via the <em>'git pull'</em> and
<em>'catkin_make'</em> mechanisms.

#### The Division of Labor
The Laelaps software spans both the Laelaps embedded target and the
networked client Linux host platforms. Laelaps works optimally when the
target functions are allocated to the real-time control of the robot, while the
hosts provide user interfaces and high-level functions such as navigation
and vision processing. To recap:
* Laelaps Embedded Target
* Laelaps Networked Host Clients(s)
