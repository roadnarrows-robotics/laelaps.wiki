# Robot Software Updates

**Target: Hekateros Embedded Robot**

## Prerequisites
* All commands below execute on target via a HDMI monitor, USB keyboard,
and USB mouse connected to the Hekateros or by an ssh window.
* Software upgrade requires Hekateros to have network connectivity and DNS services.

### &#9654; Step 1: Stop All Hekateros Services
```bash
sudo hek_service stop
```
The red Alarm LED and the blue Status LED should begin to flash, indicating no
robotic services.

### &#9654; Step 2: Update RoadNarrows System SDK Dependencies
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
sudo apt-get upgrade rnr-hekateros-dev rnr-peripherals-dev
```

### &#9654; Step 3: Update the Hekateros ROS packages
Do either substep 3.A or 3.B then 3.C.

#### &#10143; 3.A Same Distribution
Update to latest sources.
``` bash
cd /opt/rnr_ros/src/peripherals
git pull
cd /opt/rnr_ros/src/hekateros
git pull
```

#### &#10143; 3.B New Distribution
Use `git status` to see which branch a source package is cloned from.

The best way to move to a new branch is to delete and/or move the old source packages, then clone from the GitHub repository. For Jasius distribution:
``` bash
cd /opt/rnr_ros/src
rm -fr peripherals
rm -fr hekateros
git clone https://github.com/roadnarrows-robotics/peripherals
git clone https://github.com/roadnarrows-robotics/hekateros --branch jasius
``` 
See 
[**Distribution Releases**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions) for available release branches.

#### &#10143; 3.C Build
Build the Hekateros ROS packages:
``` bash
cd /opt/rnr_ros
rm -fr build/ devel/  # clean any state
catkin_make
```

### &#9654; Step 4: Restart All Hekateros Services
```bash
sudo hek_service start
```
After about a minute the red Alarm LED should turn off and the blue Status LED should be solid on.

If this does not work, try to to power cycle the system:
``` bash
sudo halt
```
Power cycle when halted.
