# Planning Stack

The planning stack is responsible for generating the path and trajectory for the robot. The planner would be taking as input the initial position of the robot, the goal position, the map and the odometry and would be giving the computed velocity commands as output. 

We plan to implement our planner as a plugin that works with the [move_base_flex](http://wiki.ros.org/move_base_flex) framework.

We plan to use both graph-based algorithms like A* and stochastic algorithms like PSO to do global path planning.

To know more about these, click the links below.

- [Move Base Flex Architecture](move_base_flex_Architecture/Introduction.md)
- Planning Algorithm
