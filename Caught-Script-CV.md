## Overview
The Caught Script uses OpenCV's color masking and contour area calculating abilities to determine the proximity between a cop and a robber robot. There are **two** versions of the Caught Script, one designed to be run _locally on an Odroid_, analyzing its own image feed, and one designed to be run _remotely on a computer_, where the computer analyzes the cop's image feed. Both scripts subscribe to the cop's image feed rostopics. Running the caught script _locally on the Odroid_ is recommended for performance purposes. 

## OpenCV's Color Masking and Contour-Area-Finding

## Distance -> Pixel Calibration

## Odroid Caught Script
Documented on the github as caught/odroid/odroid_caught_robber
(odroid_caugth_robber.py)

## Computer Caught Script
(caught_robber.py)

## Multiple Cops and Robbers
It works!




To run:
    $ ROS_NAMESPACE=<cop name>/camera/rgb rosrun image_proc image_proc
    9
    topic_name: /<cop_name>/camera/rgb/image_color

    To view video feed from cop:
    $ rosrun image_view image_view image:=/<cop_name>/camera/rgb/image_color

To Run Caught Script on Computer
$ roslaunch cops_and_robots/launch/caughtDemoCompProc.launch

$ roslaunch caught caught.launch