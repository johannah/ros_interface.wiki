
Passes control commands from dm_control to the machine running ros for the jaco arm. Will also contain control safety checks for the arm.     
[ros_interface](https://github.com/johannah/ros_interface)  

Docker for setting up ros for the Jaco arm. We expect capillano to be the machine primarily dedicated to running ros and interpreting ros_interface commands:    
[jaco_docker](https://github.com/johannah/jaco_docker)  

Example of rl algorithms for the jaco arm. Right now only implemented for mujoco arm, but goal is to have seamless interface for physical arm.    
[jaco_rl](https://github.com/johannah/jaco_rl)   

Our fork of dm_control for sending mujoco or physical arm commands for rl algorithms used in jaco_rl.   
[jaco_arm](https://github.com/johannah/dm_control/tree/jaco_arm)  





