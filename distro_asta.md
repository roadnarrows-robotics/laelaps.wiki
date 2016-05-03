# Laelaps Asta Distribution
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Distribution)<br>

![Asta][logo_asta]

Asta (real name Skippy) <em>"... was a Wire Fox Terrier dog actor who appeared
in dozens of movies during the 1930s. Skippy is best known for the role of the
pet dog "Asta" in the 1934 detective comedy The Thin Man, starring
William Powell and Myrna Loy."</em> - Wikipedia

Isn't he cute?

## Status
Released

## Brief
Asta is the first official software release of Laelaps.
It provides basic robotic functionality under ROS.

## Prerequisites
**System** | **Component** | **Branch/Version**
  ------   |   ---------   |   --------------
Laelaps Robot | Hardware | &le; 2.1 (odroid xu3); &ge; 2.2 (odroid xu4)
Laelaps Robot | OS | Ubuntu 14.04 LTS (Trusty) 32-bit armhf</td>
Laelaps Host | OS | Ubuntu 14.04 LTS (Trusty) 64-bit amd64</td>
ROS.org | ros-indigo-PACKAGE | indigo
ROS Industrial | industrial_core | branch indigo-devel
ROS Third Party | usb_cam | branch develop
RoadNarrows ROS | peripherals<br>laelaps | branch master<br>branch asta
RoadNarrows SDKs | rnr-laelaps-dev<br>rnr-peripherals-dev | &ge; 2.1.5<br>&ge; 1.3.2

## Clone
```
git clone https://github.com/roadnarrows-robotics/laelaps --branch asta
```

### Description
Asta is the very first Laelaps distribution. Basic robotic functionality was
the focus of development for this distribution. Features:
* Base line, real-time embedded software. 
* GitHub repositories.
* ROS catkin package structure.
* _**laelaps_control**_ ROS node.
* _**laelaps_panel**_ ROS node.
* _**laelaps_teleop**_ ROS node.
* _**xbox_360**_ ROS node.
* Boot-up scripts.
* Simple utilities.
* GStreamer camera support.

<!-- images -->
[logo_asta]: https://github.com/roadnarrows-robotics/laelaps/wiki/images/distro/DogAsta256.png
