A full experiment consists of running the policy translator service, the observation interface, and the main Python code. This can be done entirely on one machine or distributed across multiple machines.

## Steps

#### 1) Configure experiment
First navigate to the CnR2 folder, run `$ cnr2` to activate the CnR2 virtual environment, and then edit: config/config.yaml to the robot configuration desired. 

This is where the robots to be used, their type, and their planner type can be configured.
![Config UI](placeholder.com)

Once the desired settings have been chosen, save the config file (overwriting the current config.yaml in the config directory). Note that this file can be loaded for subsequent use by clicking 'load' and selecting config.yaml in the config directory. Then click 'run'.` This is will transfer control to the terminal window where the config UI was launched.

#### 2) Launching services
All programs launched when following instructions in the terminal can be launched manually if it is desired to see program output easily, or if multiple experiments will be run. The following instructions detail launching these programs.

First, in a new window, run:
```
$ roscore
```
Then, in another window,
```
$ roslaunch launch/vicon_sys.launch
```
Next, the policy translator and observation interface have to be started. Make sure the CnR2 virtual environment is activated by running `$ cnr2` in a new window, then
```
$ roslaunch policy_translator policy_translator_server.launch
```
In another window, `$ cnr2`, and then
```
$ roslaunch observation_interface interface.launch cop:=<cop robot>
```
replacing <cop robot> with the name of the cop whose video feed is to be displayed in the interface.

#### 3) Launching robots and cameras
In separate windows for each robot,
```
$ ssh odroid@<robot>
```
replacing <robot> with the robot name. Once connected, on each robot run,
```
$ roslaunch vicon_nav.launch
```

Next open another window (almost done!) and in separate tabs, run
```
$ ssh pi@cam<cam number>
```
then, when connected
```
$ roslaunch usb_cam usb_cam.launch
```
#### 4) Start experiment
Finally, switch back to the original window and hit 'enter' to start the experiment by running the main Python code.

Instructions on using the observation interface can be found [here](https://github.com/COHRINT/cops-and-robots-2.0/wiki/Observation-Interface).

### Distributed experiment
The experiment can be run with services distributed over multiple machines to reduce the computational load on each machine, as well as to allow for a more mobile interface. In particular, the policy translator is very computationally intensive. A distributed experiment is launched much the same way as described above with some important differences. 

These instructions assume that the ROS Kinetic and the CnR2 repository have been downloaded and installed on every machine involved in the experiment (except the robots themselves).

First, a machine must be chosen to be the ROS master. This is the machine from which roscore is run, as well as the machine that must be used to ssh into all robots in cameras. This machine also run
```
$ hostname -I
```
to determine the IP address of the master.

On all other machines also run:
```
$ hostname -I
```
to determine the IP address of machine in question. Then
```
$ export ROS_MASTER_URI=http://<master machine IP>:11311
```
and
```
$ export ROS_IP=<current machine IP>
```
before launching any ROS services or programs. On these machines, the two above export commands will need to run for every terminal window opened. To test if the distributed machines can see the master machine, run
```
$ rostopic list
```
Many topics should appear. If not, the ROS_MASTER_URI is mostly likely not set correctly. Next pick a topic that is definitely publishing, like /tf, and run:
```
$ rostopic echo <topic name>
```
If the topics can be listed but not echoed, then the ROS_IP of the distributed machine is most likely incorrect.
