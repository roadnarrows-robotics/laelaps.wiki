# Robot Software Installation
##### Navigation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#767; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>

**Target: Laelaps Embedded Robot**

The Laelaps mobile robot is shipped pre-packaged with the requisite
software and configuration. However, RoadNarrows repositories have moved to a
new hosting service as of March 11, 2016. So, for the Laelaps robots shipped
pre-configured for updates from the old repositories, the following steps are
necessary.

### Prerequisites
* All commands below execute on target via a direct connection (HDMI monitor,
USB keyboard, and USB mouse) or via an ssh window.
* Software upgrade requires Laelaps to have network connectivity and DNS
services.

### &#9654; Step 0. Verify Repository Sources
First test if Steps 1-4 are necessary.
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

#### 2.A Stable repository

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

#### 2.B Unstable repository (Not Recommended)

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
