# Running the Codebase on Husky 

## 0. Codebase Compilation
***
In the **rframe_ws** folder:
```
cmake .
sudo make -j7
sudo make install
```
***
In the **catkin_ws** folder:
```
catkin_make
```
You might need to install certain ROS packages as dependencies first.

## 1. Basics
***
On your computer, 
```
roscore
cd /opt/rframe/bin
sudo ./rframe_wmgui --config huskyInterface.cfg
```
In the World Model GUI, choose **huskyInterface** in ActionStatus list, click **Send Action Command**, the description should change from READY/PLANNING to READY/RUNNING

## 2. Vision
***
ssh into am3. in am3,
```
screen -x
```
ctrl+right to scroll to the Sem screen. ctrl+c to kill the camera launch program

```
export ROS_MASTER_URI=http://172.16.151.xxx:11311/ (xxx is your ip)
roslaunch RosHimAdonisInterface.launch (previous camera launch command)
```
***
In your computer:
```
rosrun husky_vision color_detection_node
```
You should now see the image from robot.

## 3. Motion and Planner
In your computer:
```
roslaunch husky HuskyRobot.launch (or HuskyRobotnoMap.launch)
```
You should now see the robot in RVIZ GUI.

## 4. Behavior
In your computer:
```
rosrun husky simpleBehavior.py
```
Husky should start moving!
