# veltrop-ros-pkg summary

Was actively developed between early 2010 and late 2011.

## roboard package
RoBoard drivers and support package for ROS
* PWM and serial servo control based on joint state messages
* I2C and AD Sensor abstraction

## veltrobot package
For controlling the "Veltrobot" which is based on the Kondo KHR1-HV, RoBoard and various other bit & pieces.
* URDF
* Movement system
  * Real-time gyro based balancing
  * Pose based motion scripting
  * Bind twists and other control messages to motion scripts
  * Servo trim calibration
* GUI
  * Adjust servo trim calibration
  * Capturing robot pose for later playback
* Incomplete work for navigation and obstacle avoidance
* NAOqi API bindings, mirroring Veltrobot movement system
* Teleoperation based on Kinect, Wii remotes, PS3 controller

## virtual_reality package
Stuff to enhance teleoperation.
* Vuzix VR920 support drivers and ROS abstraction node
* Control a treadmill based on Kinect data, embedded microcontroller code plus ROS node

## veltrop_stereo package
Stereo vision hacks.
* Special messages & node to send "synced" yuyv frames as a single message 
* Ability to use a stereo camera with it's CCDs rotated 90 degrees
* Stuff needed for my esoteric not-fully-compatible UVC devices

