## Reason For Creation
The Turtlebots were given a stuck evasive movement because of a configuration in the Turtlebot package where once the Turtlebot's bumper was depressed, the Turtlebot would freeze (all movement commands to the base were ignored). This configuration was problematic. For example, if the Turtlebot was turning a corner and the edge of the base chipped the wall, then the Turtlebot would cease movement and be "stuck."

## Functionality
The solution developed for this problem revolved around editing the file in the Turtlebot package that specified the cease of movement. In the Turtlebot package's 'turtlebot_node.py' (/opt/ros/indigo/lib/create_node/turtlebot_node.py), in its method check_bumpers(self, s, cmd_vel) a state machine was created that controls the Turtlebot's reaction movement if the bumpers are depressed. If the bumpers are not depressed, the cmd_vel parameter is simply returned and the state machine is not used. The helper method _move_around(self, s, cmd_vel) is used to calculate the velocity command based on the stuck movement's current state in the state machine. After completing the the evasive stuck movement, control of the base is given back (cmd_vel parameter is simply returned). **Source Code: cops-and-robots-2.0/stuck_movement/turtlebot_node.py**

## State Machine (2 States)
The Turtlebot's stuck movement reaction is a 2 part movement.
1. The Turtlebot moves backwards
2. The Turtlebot turns to the opposite direction as the side of bumper depression

### Example Scenario
Say the Turtlebot chips the wall as its turning right. The Turtlebot would enter state 1 and back up. Then, the Turtlebot would enter state 2 and turn left. Control of the Turtlebot's velocity commands would then be given back to the package.
