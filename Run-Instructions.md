### TurtleBot Bring up
  ```$ roslaunch turtlebot_bringup minimal.launch``` <br>

### RGB-D SLAM
  There are many available launch files, see [rgbdslam_v2/launch](https://github.com/shl202/Turtlebot-Localization-Using-RGB-D-SLAM/tree/master/rgbdslam_v2/launch) <br>
  I ran it from my [launch_rgbdslam.sh](https://github.com/shl202/Turtlebot-Localization-Using-RGB-D-SLAM/blob/master/launch_rgbdslam.sh) because it allows me to record the image topics while running RGB-D SLAM, which allows me to do post processing/analysis. <br>
  ```$ launch_rgbdslam [bagfile_name] [duration] ```

### (Optional) Remote Control using Teleop App
 * Enter URI of the master on the app.
 * Relay messages from the topic "/cmd_vel" to "/cmd_vel_mux/input/teleop" <br>
  ```$ rosrun topic_tools relay /cmd_vel /cmd_vel_mux/input/teleop ```
   