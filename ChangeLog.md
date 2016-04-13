# Change Log

## 2016.04.13
### Issue: Motor encoder values miscalculated
##### Behavior
The motor encoders often displayed widely range values. Since the robot odometer
is determined by the encoders, the odometer calculation was also in error.
##### Solution
Each motor encoder is a 32-bit unsigned value plus an associated 8-bit status
byte. The encoder wraps modulo 2^32. The status byte indicates motor direction
and underflow/overflow conditions. The mirrored software encoder is a 64-bit
sign value. After reverse engineering the RoboClaw encoder message, there
were two errors discovered.
* The modulo arithmetic, based on motor direction, was wrong.
* The 32-bit encoder,status byte 2-tuple should be atomically kept insync by
the firmware but this is not always the case. During a sharp velocity change
(e.g. stopping) the velocity pid will rightly try to back drive.
The status byte will indicate the _desired_ direction, not the
actual.

##### State
resolved
##### Software Components 
RoadNarrows SDK rnr-laelaps-dev 
##### Distributions
trusty repo-stable

### Issue: laelaps_panel canned movement failure
##### Behavior
Pushing a canned movement (e.g. Forward), then Stop, then the same movement
failes to engage the motors.
##### Solution
The associated kinodynamic action failed to clear its state properly after the
stop was issue. Now cleared.
##### State
resolved
##### Software Components 
RoadNarrows SDK rnr-laelaps-dev 
##### Distributions
trusty repo-stable

## 2016.04.06
### Issue: Individual alarms improperly calculated
##### State
resolved
##### Software Components 
RoadNarrows SDK rnr-laelaps-dev 
##### Distributions
trusty repo-stable

## 2016.03.09
### Issue: Xbox360 hot plug-in failure
##### Behaviour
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
