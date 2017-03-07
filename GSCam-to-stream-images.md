Thanks to [PacoDu](https://github.com/PacoDu) who found this solution


## Instruction

### Disable autonomous life behavior
Go to Pepper web interface > Advance configuration > Alive by default OFF. Then reboot the robot.   

### Clone and build GSCam 
* Clone GSCam in your catkin `src` folder:   
`git clone git@github.com:lagadic/gscam.git`
* Change to branch   
`git checkout --track origin/pepper-indigo-devel`   
* Run a `catkin_make` 

### Launch gstream 
* Connect to the robot via SSH   
* Launch streaming for the Front Camera:   
`gst-launch-0.10 -v v4l2src device=/dev/video0 ! video/x-raw-yuv,width=640,height=480,framerate=30/1 ! ffmpegcolorspace ! jpegenc ! multipartmux! tcpserversink port=3001`   
 and for the Bottom Camera:   
`gst-launch-0.10 -v v4l2src device=/dev/video1 ! video/x-raw-yuv,width=640,height=480,framerate=30/1 ! ffmpegcolorspace ! jpegenc ! multipartmux! tcpserversink port=3002`   

### Publish stream with GSCam
`roslaunch gscam pepper_stream.launch`
 
