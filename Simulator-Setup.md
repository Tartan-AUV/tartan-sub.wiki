# Simulator Setup

## Computer Setup (I know this works)
1. Ubuntu 16.04
2. ROS Kinetic
3. Gazebo 7 or 9 (7 more stable)

## Get the simulator and install it.
1. In our terminal `cd ~`
2. `git clone https://github.com/CMU-AUV/tartan-sub`
3. `cd tartan-sub/simulation-essentials/`
4. `chmod +x simulator_install.sh`
5. `./simulator_install.sh`

## Trying the simulator to see if works
1. `cd ~/catkin_ws/src/tartan-sub/simulator_launch`   
2. `roslaunch simulator_uuv.launch` 

