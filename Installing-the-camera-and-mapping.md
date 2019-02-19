
For our project we used the Intel® RealSense™ R200 camera that includes a depth sensor and a RGB sensor.
Some important facts for the use: 
connectivity USB 3.0
range indoor 0,4m - 2,8m
horizontal field of view: 59° +/-5°

**Installation**


Bevor installing the needed packages fort the RealSense. It is important to check the prerequisites for it. You need the kernel source files. For enabling to download it follow the link http://wiki.ros.org/librealsense#Installation_Prerequisites
For using the RealSense camera you need the following two packages „librealsense“ and „realsense_camera“. „librealsense“ is a library driver for communication with Real Sense camera. "realsense_camera“ is a node for publishing camera data using the librealsense.
If the turtlebot packages are already installed the default setup must be changed to the configuration for the RealSene. It is descriped here http://wiki.ros.org/turtlebot/Tutorials/indigo/Alternative%203D%20Sensor%20Setup.

**Mapping**

For creating a map you can use the launch file „tb_mappingWithJoy.launch“. Then you can start mapping in RViz. But there two points you have to keep in mind.  To get a good map which is completely scanned, you must drive the kobuki very slowly. Only when the area in front of the camera changed from grey to white it is mapped. 
The second point belongs to characteristics of the area you want to map. For the orientation and localization while mapping, you need a number of distinctive points in the field view.  Caused by the small field view of camera the mapping is not easy like with a laser scanner which often has a field of view about 180° or more.
But by upgrading the area/room with flat surfaces in one part and some distinctive corners in the other part, for example with wooden planks, you get a good and quick result.