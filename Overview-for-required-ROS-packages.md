First of all: This project has been created in **ROS kinetic**, which requires Ubuntu 16.04.
Check here for ROS: http://wiki.ros.org/ROS

The full installation already contains most of the required packages. The list below shows some additional packages used in this project. Follow the links for further instrucions:

**Gazebo**

If you want to run this project in a simulation, you'll need to have Gazebo installed on your computer. There is also a prebuilt Gazebo-map in the maps folder which can be used in a simulation.
http://wiki.ros.org/gazebo_ros_pkgs

**Kobuki Gazebo**

In addition there is an already fully functioning Kobuki model for Gazebo, which is used in this project:
http://wiki.ros.org/kobuki/Tutorials/Gazebo%20Simulation

**Joy**

The joy-package allows robot controls via joystick. This package has been used for the mapping part.
http://wiki.ros.org/joy

Use jstest for calibration if needed: https://github.com/recalbox/recalbox-os/wiki/Teste-deine-Joysticks-mit-jstest-(DE)