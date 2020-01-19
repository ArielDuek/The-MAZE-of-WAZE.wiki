the Robot and the Fruit is implement the interface elementsInTheGame, this interface inherits the node_data interface (which is in the project we were based on).

## Robot:
Each robot has the following components:
* id: Robot Number
* value: The amount of fruit the robot was able to collect
* src: The vertex from which the robot came out
* dest: The vertex to which the robot will go
* speed: The speed of the robot
* pos: The location of the robot
* Pic: The image that represents the robot
* path: The robot's way to the fruits
* robotFruit: The fruits of the robot

we choose to represent the robots with super heroes: 

![blackWidoew](https://user-images.githubusercontent.com/57855070/72688152-33545580-3b0d-11ea-98dc-464896538e68.png)

![spidermen](https://user-images.githubusercontent.com/57855070/72688190-731b3d00-3b0d-11ea-8399-a04b429ba0dc.png)

![captainAmerica](https://user-images.githubusercontent.com/57855070/72688209-980fb000-3b0d-11ea-9cf0-ac47117dbce7.png)

for all the robot in the game we have an object named Robot contain.

## Fruit:
Each Fruit has the following components:
* value: The value of the Fruit
* type: The type of the Fruit, can be -1 or 1
* Point3D pos: The location of the Fruit in the graph
* Pic: the picture of the Fruit

we choose to represent the Fruits with power stones: 
![greenStone](https://user-images.githubusercontent.com/57855070/72688228-cd1c0280-3b0d-11ea-9ed7-caa4c91b55cd.png)
![redStone](https://user-images.githubusercontent.com/57855070/72688248-f046b200-3b0d-11ea-8079-fcbddb8425e6.png)

for all the fruit we have an object named Fruit contain.