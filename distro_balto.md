# Laelaps Balto Distribution
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Distribution)<br>

![Balto][logo_balto]

Balto <em>"... was a black and white Siberian husky sled dog who led his team
on the final leg of the 1925 serum run to Nome, in which diphtheria antitoxin
was transported from Anchorage, Alaska, to Nenana, Alaska, by train and then to
Nome by dog sled to combat an outbreak of the disease."</em> - Wikipedia

What a man.

## Status
In development (expected stable, official branch release 2016.06.30)

## Brief
Balto is the next official software release for Laelaps. It will provide 
extended features and visualizers for the robot. 

## Prerequisites
Note that all prerequisites are subject to change.

**System** | **Component** | **Branch/Version**
  ------   |   ---------   |   --------------
Laelaps Robot | Hardware | &le; 2.1 (odroid xu3); &ge; 2.2 (odroid xu4)
Laelaps Robot | OS | Ubuntu 16.04 LTS (Xenial) 32-bit armhf</td>
Laelaps Host | OS | Ubuntu 16.04 LTS (Xenial) 64-bit amd64</td>
ROS.org | ros-kame-PACKAGE | indigo
ROS Industrial | industrial_core | branch kame-devel
ROS Third Party | usb_cam | branch develop
RoadNarrows ROS | peripherals<br>laelaps | branch master<br>branch balto
RoadNarrows SDKs | rnr-laelaps-dev<br>rnr-peripherals-dev | &ge; 2.1.5<br>&ge; 1.3.2

## Clone
<b>Note:</b> Use master branch until the balto branch is released.
```
git clone https://github.com/roadnarrows-robotics/laelaps --branch balto
```

### Description
Planned distro functionality includes:
* gazebo
* standard ROS skid steering support
* localization and navigation


<!-- images -->
[logo_balto]: https://github.com/roadnarrows-robotics/laelaps/wiki/images/distro/DogBalto256.png
