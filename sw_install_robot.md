# Robot Software Installation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>

**Target: Laelaps Embedded Robot**

The Laelaps mobile robot is shipped pre-packaged with the requisite
software and configuration so these installation steps are typically not needed.
However, we are dealing with software...

### Prerequisites
* All commands below execute on target via a direct connection (HDMI monitor,
USB keyboard, and USB mouse) or via an ssh window.
* Software installation requires Laelaps to have network connectivity and DNS
services.

### &#9654; 1. Setup your keys
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

### &#9654; 2. Setup your sources.list

#### &#10143; 2.1 Stable repository

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

#### &#10143; 2.2 Unstable repository (Not Recommended)

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```

### &#9654; 3. Apt Update
Update the apt cache.
``` bash
sudo apt-get update
```

### &#9654; 4. Apt Install RNR SDKs
Install the required RoadNarrows packages.
``` bash
sudo apt-get install rnr-laelaps-dev rnr-peripherals-dev
```
