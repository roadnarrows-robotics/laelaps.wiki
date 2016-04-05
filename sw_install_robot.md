# Robot Software Installation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>

**Target: Laelaps Embedded Robot**

The Laelaps mobile robot is shipped pre-packaged with the requisite
software and configuration.
**However for robots shipped prior to April 2016 the official ROS and
RoadNarrows SDK repositories have moved and, therefore, re-installation is
required**

### Prerequisites
* All commands below execute on target via a direct connection (HDMI monitor,
USB keyboard, and USB mouse) or via an ssh window.
* Software installation requires Laelaps to have network connectivity and DNS
services.

### &#9654; Step A. Verify Official ROS Installation Repository Sources
Test if ROS needs to be re-installed.
```bash
cat /etc/apt/sources.list.d/ros-latest.list
```

If the contents of the file point to repositories at namniart.com, 
such as the output `deb http://packages.namniart.com/repos/ros trusty main`,
then an uninstall and install of the official ROS packages are required. 

Follow these instructions:
[**Re-Install ROS**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_reinstall_ros)>.

### &#9654; Step B. Verify RoadNarrows SDK Repository Sources
Test if 
```bash
cat /etc/apt/sources.list.d/rnr.sources.list
```

If there is no file or if the contents contain the URL domain and directory
component `http://roadnarrows.com/distro/...`
then perform the following steps.

### &#9654; Step 1. Setup your keys
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

### &#9654; Step 2. Setup your sources.list

#### 2.1 Stable repository

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

#### 2.2 Unstable repository (Not Recommended)

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```

### &#9654; Step 3. Apt Update

Update the apt cache
``` bash
sudo apt-get update
```

### &#9654; Step 4. Apt Install RNR SDKs
Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-laelaps-dev rnr-peripherals-dev
```
