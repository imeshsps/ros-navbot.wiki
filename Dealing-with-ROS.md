Now the next thing is getting our robot ROS ready.. So first we have to make our robot obey to the commands from ROS. Take a look at the following figure.

![](https://i.imgur.com/rSKvRTy.jpg)

Let's take a look at what each node does..

### Teleop Twist Keyboard

At first, to send velocity commands and control our robot manually we use this node. It allows us to control robot with terminal. After you run this node, It will look like this..

![](https://i.ytimg.com/vi/a71oSx9HNY0/hqdefault.jpg)  

So simply, by pressing i j k l and , you can send velocity commands to move your robot. The massages published to /cmd_vel topic by this node will looks like this..

linear:
  x: 0.5
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0
