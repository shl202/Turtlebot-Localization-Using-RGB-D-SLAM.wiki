In our setup, we use a TurtleBot 2, a laptop to run RGB-D SLAM and send velocity commands, and an android phone to send teleop commands to the laptop to move the TurtleBot remotely. Here's a simple diagram of our setup.

![Setup Diagram](https://github.com/shl202/Turtlebot-Localization-Using-RGB-D-SLAM/blob/master/setup.PNG)

# Requirements
* [Turtlebot 2](http://www.turtlebot.com/)
* [Ubuntu 14.04](http://releases.ubuntu.com/14.04/)
* Android phone (Optional)


# Setup Instructions:
<sub>(*Disclaimer: Don't be deceived by how short this set up guide is! Most of the hyperlinks in this guide are links to a complete guide to setup a specific part needed for this project. It will take several hours to setup up everything properly! OpenNi is great tool to visualize RGB-D SLAM, and network setup is useful for controlling Turtlebot remotely. They are nice features to have but neither are necessary for RGB-D SLAM to work with a TurtleBot.)</sub>

Install [ROS indigo](http://wiki.ros.org/indigo/Installation/Ubuntu), which is a opensource robotics frame work that we are using.


Follow instructions [here](http://wiki.ros.org/Robots/TurtleBot) to setup the TurtleBot.


Follow the instructions on the [rgbdslam v2 github page](https://github.com/felixendres/rgbdslam_v2) (for ROS indigo + ubuntu 14.04) to set up RGB-D SLAM algorithm for mapping.


Install OpenCV 2.4.12. (Note: ROS indigo uses OpenCV2 by default), because OpenCV is a dependency for RGB-D SLAM. 
 * [Installation instruction](http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html)  
 * Download link for [OpenCV 2.4.12](http://opencv.org/downloads.html)  


(Optional) Install Openni to launch rgbdslam with UI: 
 * Installation from commandline: 
  ```$ sudo apt-get install ros-indigo-openni-launch```
 * Package summary: [link](http://wiki.ros.org/openni_launch)


(Optional) Network Setup for remote control: 
 * [Network Setup](http://wiki.ros.org/ROS/NetworkSetup)
 * For example, if your IP address is 10.0.0.1, then you will need to use the following commands:
  ```$ export ROS_IP=10.0.0.1``` <br>
  ```$ export ROS_HOSTNAME=10.0.0.1``` <br>
  ```$ export ROS_MASTER_URI=http://10.0.0.1:11311``` 
 * [Teleop App](https://play.google.com/store/apps/details?id=com.github.rosjava.android_apps.teleop.indigo&hl=en)


### Congratulation for coming this far! 
### Now you are ready for [run instructions](https://github.com/shl202/Turtlebot-Localization-Using-RGB-D-SLAM/wiki/Run-Instructions)!