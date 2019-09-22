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
10. `git clone https://github.com/uuvsimulator/uuv_simulator.git`
11. `cd tartan-sub/simulation-essentials/`
12. `chmod +x simulator_install.sh`
13. `./simulator_install.sh` (change all the melodic to kinetic if you are using kinetic)

## Trying the simulator to see if works
1. `cd ~/catkin_ws`
2. `source devel/setup.bash`
3. `roslaunch tartan-sub qualify.launch` 

