# Configure experiment

## 1. Edit config/config.yaml for the experiment. See the top of the file for help. 
* map (mapA, mapB, mapC)
* cop_rob: label 'rob'/'cop'/'no'
* robots: to select the robot's goal planner label 'simple'/'pomdp'/'stationary'. See the wiki section on goal planners for help.
**Note**, only a cop can have a pomdp goal planner. If the robot is marked as 'no' in the cop_rob section, the goal_planner has no significance. 
## 2. Launching CnR 2.0
* Start a roscore on your local machine.
```
$ roscore
```
* Start Vicon
``` 
$ roslaunch launch/vicon_sys.launch
```
**Note**, you should only see an error (in red) on the web_video_server. If you see an error (in red) about vicon_bridge then source your catkin_ws's devel/setup.bash
* Enter the python virtual environment cnr2 and start the policy translator.
```
$ cnr2
(cnr2) $ roslaunch policy_translator policy_translator.launch
```
**Note**, if ros cannot find policy_translator.launch then source your catkin_ws's devel/setup.bash file
* Again enter the python virtual environment cnr2 and start the observation interface. For the param 'cop:=' choose from 'deckard', 'roy','pris' or 'zhora'. It should look like " cop:='deckard' "
```
$ cnr2
(cnr2) $ roslaunch observation_interface interface.launch cop:=<cop robot>
```
## 3.Launching Robots & Cameras
* Connect to the Odroids via ssh. Replace <robot> with the robot name
```
$ ssh odroid@<robot>
```
* For a robber robot run:
```
$ rob
```
* For a cop robot run:
```
$ cop 

