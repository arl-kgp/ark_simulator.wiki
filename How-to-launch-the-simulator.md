## To install the simulator:
* Clone the repository and run the setup script by `./sim_setup.sh`

## To run a demo:

_in Terminal 1_  
* ```source ~/ark_simulation/sim_catkin_ws/devel/setup.bash```
* ```cd ~/ark_simulation/ardupilot/ArduCopter/```
* ```../Tools/autotest/sim_vehicle.sh -j 4 -f Gazebo --map --console```

_in Terminal 2_  
* ```cd ~/ark_simulation/sim_catkin_ws```
* ```source devel/setup.bash```
* ```roslaunch ardupilot_sitl_gazebo_plugin erlecopter_spawn.launch```

_in Terminal 1 (only once)_  
* ```param load /[path_to_your_home_directory]/ark_simulation/ardupilot/Tools/Frame_params/Erle-Copter.param```