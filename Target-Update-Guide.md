### Prerequisites
* All commands below execute on target via a terminal window connected to the Laelaps console port or by an ssh window.
* Software upgrade requires Laelaps to have network connectivity and DNS services.

### &#9654; Step One: Stop All Laelaps Services
```bash
sudo laelaps_service stop
```

### &#9654; Step Two: Update RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. 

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

### &#9654; Step Three: Update the Laelaps ROS packages
Do either substep 3.A or 3.B then 3.C.

#### &#10143; 3.A Same Distribution
Update to latest sources.
``` bash
cd /opt/laelaps_ros/src/peripherals
git pull
cd /opt/laelaps_ros/src/laelaps
git pull
```

#### &#10143; 3.B New Distribution
Use `git status` to see which branch a source package is cloned from.

The best way to move to a new branch is to delete the old source packages,
then clone from the GitHub repository:
``` bash
cd /opt/laelaps_ros/src
rm -fr peripherals
rm -fr laelaps
git clone https://github.com/roadnarrows-robotics/peripherals
git clone https://github.com/roadnarrows-robotics/laelaps
``` 
See 
[**Distribution Releases**](https://github.com/roadnarrows-robotics/laelaps/wiki/Distributions) for available release branches.

#### &#10143; 3.C Build
Build the Laelaps ROS packages:
``` bash
cd /opt/laelaps_ros
rm -fr build/ devel/  # clean any state
catkin_make
```

### &#9654; Step Four: Restart All Laelaps Services
```bash
sudo laelaps_service start
```

If this does not work, try to to power cycle the system:
``` bash
sudo halt
```
Power cycle when halted.
