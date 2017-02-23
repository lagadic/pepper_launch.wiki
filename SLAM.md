# Objective:   
Test SLAM algorithms with Pepper. Possibly using the camera and the depth sensor.

## SLAM algorithms: 
* [ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2)   
 Real-time SLAM library for Monocular, Stereo and RGB-D cameras that computes the camera trajectory and a sparse 3D reconstruction.
 * Example: [Salt-Pepper Project](https://www.youtube.com/watch?v=evFsnWH_bpY) with [video](https://www.youtube.com/watch?v=evFsnWH_bpY)
* [Gmapping](http://wiki.ros.org/gmapping)   
The gmapping package provides laser-based SLAM (Simultaneous Localization and Mapping), as a ROS node called slam_gmapping. Using slam_gmapping, you can create a 2-D occupancy grid map (like a building floorplan) from laser and pose data collected by a mobile robot.   
* [amcl](http://wiki.ros.org/amcl)   
Probabilistic localization system for a robot moving in 2D.
* [RTABMAP](http://wiki.ros.org/rtabmap_ros)   
RGB-D SLAM approach based on a global loop closure detector with real-time constraints.   
* [Google Cartographer](https://github.com/googlecartographer/cartographer):   
Cartographer is a system that provides real-time simultaneous localization and mapping (SLAM) in 2D and 3D across multiple platforms and sensor configurations.
 * Tested with turtlebot in ROS: [link](https://github.com/googlecartographer/cartographer_turtlebot)

