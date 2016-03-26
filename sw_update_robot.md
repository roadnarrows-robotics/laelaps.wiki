# Robot Software Updates
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>

**Target: Laelaps Embedded Robot**

## Prerequisites
* All commands below execute on target via a direct connection (HDMI monitor,
USB keyboard, and USB mouse) or via an ssh window.
* Software upgrade requires Laelaps to have network connectivity and DNS
services.

### &#9654; Step 1: Stop All Laelaps Services
```bash
sudo laelaps_service stop
```
The RGB Status LED will begin to flash green to indicate no robotic services.

### &#9654; Step 2: Update RoadNarrows SDK Dependencies
RoadNarrows maintains a debian package repository for their core software
applications, libraries, and interface files.

Resynchronize the package index files from their sources.
This substep only needs to be performed if the update is not automatically 
ran periodically.
``` bash
sudo apt-get update
```

Upgrade to the latest RoadNarrows packages.
``` bash
sudo apt-get upgrade rnr-laelaps-dev rnr-peripherals-dev
```

### &#9654; Step 3: Update Laelaps ROS
Do either substep 3.A or 3.B then 3.C.

#### &#10143; 3.A Same Distribution
Update to latest sources.
``` bash
cd /opt/rnr_ros/src/peripherals
git pull
cd /opt/rnr_ros/src/laelaps
git pull
```

#### &#10143; 3.B New Distribution
Use `git status` to see which branch a source package is cloned from.

The best way to move to a new branch is to delete and/or move the old source
packages, then clone from the GitHub repository. For Asta distribution:
``` bash
cd /opt/rnr_ros/src
rm -fr laelaps
git clone https://github.com/roadnarrows-robotics/laelaps --branch asta
``` 
See 
[**Distribution Releases**](https://github.com/roadnarrows-robotics/laelaps/wiki/Distributions) for available release branches.

#### &#10143; 3.C Build
Build the Laelaps ROS packages:
``` bash
cd /opt/rnr_ros
rm -fr build/ devel/  # clean any state
catkin_make
```

### &#9654; Step 4: Restart All Laelaps Services
```bash
sudo laelaps_service start
```
In less than a minute the RGB Status LED should be white, assuming no alarms
are present.

If this does not work, try to to power cycle the system:
``` bash
sudo halt
```
Power cycle when halted.
