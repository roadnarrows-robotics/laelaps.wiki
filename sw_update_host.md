# Host Software Updates
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>

**Target: Laelaps Networked Host**

## Prerequisites
* Software upgrade requires Laelaps to have network connectivity and
DNS services.

### &#9654; 1. Update RoadNarrows SDK Dependencies
RoadNarrows maintains a debian package repository for their core software
applications, libraries, and interface files.
Depending on you Ubuntu configuration, the RoadNarrows SDKs
may be semi-automatically upgraded.
``` bash
sudo apt-get update
```

Update the required RoadNarrows packages
``` bash
sudo apt-get upgrade rnr-laelaps-dev rnr-peripherals-dev
```

### &#9654; 2. Update Laelaps ROS
Do either substep 2.1 or 2.2 then 2.3.

**&#8658; Note:**
The host distribution branch must match the target distribution.

#### &#10143; 2.1 Same Distribution
Update to latest sources.
``` bash
cd ~/catkin_rnr/indigo/src/peripherals
git pull
cd ~/catkin_rnr/indigo/src/laelaps
git pull
```

#### &#10143; 2.2 New Distribution
Use `git status` to see which branch a source package is cloned from.

The best way to move to a new branch is to delete the old source packages,
then clone from the GitHub repository. For the Asta distribution:
``` bash
cd ~/catkin_rnr/indigo/src
rm -fr laelaps
git clone https://github.com/roadnarrows-robotics/laelaps --branch asta
``` 
See 
[**Distribution Releases**](https://github.com/roadnarrows-robotics/laelaps/wiki/Distributions) for available release branches.

#### &#10143; 2.3 Build
Build the Laelaps ROS packages:
``` bash
cd ~/catkin_rnr/indigo
rm -fr build/ devel/  # optionally clean any state
catkin_make
```
