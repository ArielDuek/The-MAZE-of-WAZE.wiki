# **_The main idea -_**
our algorithm is based so that every robot has a path list that is updated according to the new fruits added to the game board, the robot lists will not overlap.
Adding a new fruit to a list of robots will be after a test that pays to add the fruit to the list. 
We use the TSP algorithm to build and update the list.

## _Explanation of the algorithm-_
In the initial fruit distribution to robots, 
we put all fruits into the first robot and from there we transferred fruit to the other robots by calculating a total distance of each robot's current fruit status using the TSP on its fruit list, 
and after best distributing each robot, 
we placed at the beginning of the path obtained from the TSP activated on its final fruit.

Once the bots are positioned the game starts and during the game some of the fruits are eaten and instead of new fruits appear, 
the algorithm finds all changes and updates each robot its new fruit list by TSP, 
thus maintaining track efficiency and duplication between the robots' fruit lists.