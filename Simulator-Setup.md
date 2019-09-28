# Simulator Setup

## Computer Setup (I know this works)
1. Ubuntu 16.04 with ROS Kinetic. or Ubuntu 18 with ROS Melodic. (Full ROS Desktop Install).

## Get the simulator and install it.

1. `mkdir -p ~/catkin_ws/src`
2. `cd ~/catkin_ws`
3. `catkin_make`
4. `cd src`
5. `git clone https://github.com/Tartan-AUV/tartan-sub`
6. `sudo apt-get install ros-(melodic or kinetic)-mavros*`
7. `Remove all the darknet-ros(line 21-22) from catkin_ws/src/tartan-sub/CMakeLists.txt`
7. `cd ..` 
8. `catkin_make`
9. `cd src`
10. `sudo pip install pymap3d`
11. `git clone https://github.com/uuvsimulator/uuv_simulator.git`
12. `cd tartan-sub/simulation-essentials/`
13. `chmod +x simulator_install.sh`
14. `./simulator_install.sh` (change all the melodic to kinetic if you are using kinetic)

## Trying the simulator to see if works
1. `cd ~/catkin_ws`
2. `source devel/setup.bash`
3. `roslaunch tartan-sub qualify.launch` 

## Fixing camera angle of the simulator
```


diff --git a/uuv_descriptions/urdf/rexrov_sensors.xacro b/uuv_descriptions/urdf/rexrov_sensors.xacro

index 331f10e..102e43f 100644

--- a/uuv_descriptions/urdf/rexrov_sensors.xacro

+++ b/uuv_descriptions/urdf/rexrov_sensors.xacro

@@ -46,7 +46,7 @@

 

   <!-- Mount a camera -->

   <xacro:default_camera namespace="${namespace}" parent_link="${namespace}/base_link" suffix="">

-    <origin xyz="1.15 0 0.4" rpy="0 0.6 0"/>

+    <origin xyz="1.15 0 0.4" rpy="0 0 0"/>

   </xacro:default_camera>

 

   <xacro:default_camera namespace="${namespace}" parent_link="${namespace}/base_link" suffix="right">


```

