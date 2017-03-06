Using pepper_robot/pepper_sensor_py:

|                 | Ethernet Inria | Ethernet direct link | WiFi 2.4 GHz (1) | WiFi 5 GHz (2) subNetwork |
|-----------------|----------------|----------------------|------------------|---------------------------|
|  Camera 640x480 | 10 Hz          | 30 Hz                | 1 Hz             | 9 Hz                      |
| Camera 320x240  | 30 Hz          | 30 Hz                | 7 Hz             | 20 Hz                     |

(1) NETGEAR WN203   
(2) TP-LINK AC 1750

Using naoqi_driver modified (using YUV color)

|                 | Ethernet       |  WiFi 5 GHz          | 
|-----------------|----------------|----------------------|
|  Camera 640x480 | / Hz           | 14 Hz                | 
| Camera 320x240  | / Hz           | 30 Hz                | 

Using gstreamer and ROS

|                 | Ethernet       |  WiFi 5 GHz          | 
|-----------------|----------------|----------------------|
|  Camera 640x480 | / Hz           | 24 Hz                | 
| Camera 320x240  | / Hz           | 24 Hz                | 

