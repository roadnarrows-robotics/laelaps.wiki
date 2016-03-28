# Change Log

## 2016.03.09
### Issue: Xbox360 hot plug-in failure
##### Problem
Sometimes the xbox_360 daemon process misses the event of an Xbox360 being
plugged into a powered on, operational robot.
##### Solution
Moving to a faster processor resulted in the xbox_360 daemon being inotified 
much faster of the event of a controller being plugged in.
However, the system had not fully negotiated the USB connection resulting in
an open() failure. Adding a fixed wait time between the inotify
event and opening the Xbox360 device resolved the problem.
##### State
resolved
##### Software Components 
RoadNarrows ROS hid xbox_360 daemon/ROS node.
##### Distributions
master
