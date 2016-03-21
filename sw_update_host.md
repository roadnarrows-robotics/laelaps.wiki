## Prerequisites
* The software installation procedures must have completed. (See [Host Installation Guide](https://github.com/roadnarrows-robotics/laelaps/wiki/Host-Installation-Guide))

### &#9654; Step One: Update RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. Depending on you Ubuntu configuration, the RoadNarrows System SDK packages may be semi-automatically upgraded.

Update the required RoadNarrows packages
``` bash
sudo apt-get upgrade rnr-laelaps-dev rnr-peripherals-dev
```

### &#9654; Step Two: Installing the Laelaps ROS packages
Do either substep 3.A or 3.B then 3.C.

**&#8658; Note:**
The host distribution branch must match the target distribution.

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
