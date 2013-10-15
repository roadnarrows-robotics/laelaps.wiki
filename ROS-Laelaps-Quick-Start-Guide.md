##Prerequisites:
The Laelaps ROS packages were developed under:
* _Ubuntu 12.04 64-bit_
* _ROS Groovy Galapagos_

##Installation:
###Step One: Install Ubuntu:
**Instructions for installing Ubuntu 12.04 can be found here:**
 * [ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop) -- 64 bit 

###Step Two: Install ROS Groovy
**Instructions for installing ROS Groovy can be found here:**
 * [http://www.ros.org/wiki/groovy/Installation/Ubuntu] (http://www.ros.org/wiki/groovy/Installation/Ubuntu)

Install utilities for new _catkin_ build system
``` bash
sudo apt-get install python-wstool
```

Run rosdep
```bash
sudo rosdep init
rosdep update
```

Source the ROS configuration files:
``` bash
sudo source /opt/ros/groovy/setup.bash
```

If you are new to ROS, you can learn about the basics here:
 * [http://www.ros.org/wiki/ROS/Tutorials](http://www.ros.org/wiki/ROS/Tutorials)

Additional information coming soon!
