# The Caught Script
The Caught Script uses OpenCV's color masking and contour area calculating abilities to determine the proximity between a cop and a robber robot. There are two versions of the Caught Script, 


To run:
    $ ROS_NAMESPACE=<cop name>/camera/rgb rosrun image_proc image_proc
    9
    topic_name: /<cop_name>/camera/rgb/image_color

    To view video feed from cop:
    $ rosrun image_view image_view image:=/<cop_name>/camera/rgb/image_color

To Run Caught Script on Computer
$ roslaunch cops_and_robots/launch/caughtDemoCompProc.launch

$ roslaunch caught caught.launch