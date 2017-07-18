## Overview
The Caught Script uses OpenCV's color masking and contour area calculating abilities to determine the proximity between a cop and a robber robot. There are **two** versions of the Caught Script, one designed to be run _locally on an Odroid_, analyzing its own image feed, and one designed to be run _remotely on a computer_, where the computer analyzes the cop's image feed. Both scripts subscribe to the cop's image feed rostopics. Running the caught script _locally on the Odroid_ is recommended for performance purposes. The distance for a robber catch can be configured in caught.launch or odroid_caught.launch with the param 'catch_dist'. 

## OpenCV's Color Masking and Contour-Area-Finding
When the caught_callback receives an image from the cop's image topic (/<cop_name>/camera/rgb/image_color) it converts the sensor_msgs.Image to a cv image using cv_bridge. The caught node in its initialization created a robber_info dictionary that contains the RGB color values of the robber(s) and converted the rosparam catch_dist to a pixel area magnitude called caught_val. After color masking the cv image for the robber's colors, it creates contour lines based on the color mask. The callback then finds the largest contour and calculates its area. If the resulting area is larger than caught_val, the callback will publish the robber's name to the caught topic.

## Jail Robber
After the caught_callback publishes, further image analysis is stopped until the /caught_confirm callback (jail_robber()) receives a message. If the message confirms the catch, then the caught_callback will no longer check for that robber's colors. If the message is negative, then the caught_callback will ignore a certain number of proceeding Image msgs, enough for the cop to move and no longer be viewing the object causing the false catch (wait_time). 

## Subscribers to /caught
In version 1.6 and 2.0, the observation interface opens a popup box that prompts the user to either confirm the catch of the robber or label it as a false catch. This response is then published to /caught_confirm. Testing can be done by executing the test_caught.py file. 

## Distance -> Pixel Calibration
##### Directory: CnR_2.0/caught/calib
A convenient interface for configuring the "catch distance," distance between a cop and robber robot to declare that the cop has actually caught the robber. Simply add the cmd line arg catch_dist:="#" when launching odroid_caught.launch on the odroid or in caught.launch when running on a remote computer. Pass in the value of this arg when including the file in another launch file. To re-calibrate: Gather points and insert them into dist_pixel_calib.csv. (the .ods format exists to generate the .csv using LibreOffice). find_cam_calib.py currently outputs the best quadratic fit of the camera data. Future projects may include fitting an exponential equation to the data and then using those coefficients for the catch distance interface.    

## Launch
For running the caught script on:
* **Odroid**
1. On Odroid: run/include the caught.launch file in the caught rospackage.
* **Computer**
1. On Computer: run/include the caught.launch file in the caught rospackage.
2. On Odroid: run/include 3dsensor.launch with correct params (e.g. caughtDemoCompProc.launch or vicon_nav.launch)

## Odroid Caught Script
##### caught/odroid/caught_robber.py
This recommended version is meant to be run locally on a cop's Odroid. It can be launched with odroid/launch/odroid_caught.launch. On the Odroid, it is located within the 'caught' rospackage (~/catkin_ws/src/caught). The current version (1.5) is stable.  

## Computer Caught Script
##### caught/src/caught_robber_comp.py
This version runs on a computer. It is significantly slower than running on the Odroid, by >50% depending on wireless connectivity. Multiple cop capability is available by altering the caught.launch file in the node caught_robber's 'cops' param, adding to the list. Multiple cop mode would be better carried out by running the caught script on each cop's Odroid. This version is best used for testing the color masking, using the roslaunch param 'show_mask' when launching with /caught/launch/caught.launch. 'show_mask' will display the color mask CV applies according to the values specified in robber_colors.yaml. This version requires that a launch file that launches 3dsensor.launch (such as caughtDemoCompProc.launch for teleop control also or vicon_nav.launch) run locally on the Odroid in order to properly configure the camera. Those launch files already have the correct 3dsensor launch params. 

## Multiple Cops and Robbers
#### Multiple Robbers
Add each additional robber's RBG values to robber_colors.yaml on each machine running a caught script. The caught script will then expand its search for that robber.
#### Multiple Cops
For each additional cop install the caught package and update the robber_colors.yaml file. Simply launch caught.launch on each cop. (Although the caught script for a computer permits analysis of multiple cops' video feed, it does not guarantee equal number of frames being analyzed for both cops. Depending on connectivity, one cop may get a larger percentage of their frames being analyzed over another cop.)




To run:
    $ ROS_NAMESPACE=<cop name>/camera/rgb rosrun image_proc image_proc
    9
    topic_name: /<cop_name>/camera/rgb/image_color

    To view video feed from cop:
    $ rosrun image_view image_view image:=/<cop_name>/camera/rgb/image_color

To Run Caught Script on Computer
$ roslaunch cops_and_robots/launch/caughtDemoCompProc.launch

$ roslaunch caught caught.launch