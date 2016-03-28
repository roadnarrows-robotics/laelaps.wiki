# Change Log

## 2016.03.09
### Fixed Xbox360 hot plug issue
#### Problem
Sometimes the xbox_360 daemon process misses the event when an Xbox360 is
plugged into a operational robot.
#### Solution
Moving to a faster processor resulted in the xbox_360 daemon being inotified 
much faster that a controller was plugged in. However, the system had not
fully negotiated the USB connect. Adding a fixed wait time between the inotify
event and opening the Xbox360 resolved the problem.
#### Software Components 
RoadNarrows ROS hid xbox_360 daemon/ROS node.
#### Bug State
resolved
#### Branches
master
