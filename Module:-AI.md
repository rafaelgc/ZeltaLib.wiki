The AI module implements the A* algorithm in the Pathfinding class that will allow you to find the shortest path between two points in a map.

Maps, and how the player moves on it, can vary greatly depending on our game. As you may expect, the zt::Pathfinding runs a generic algorithm, it will be your task to define the rules of the movement.

The map and the rules of the movement are defined inheriting from the zt::IGraph class. Once you have your class with your rules you pass it to the pathfinding algorithm and it will find the shortest path.

zt::IGraph declares three methods that you'll have to implement:
- getAdjacents(): given a point in your map, what other points can you reach in 'one step'?
- cost(): given two adjacent points, what is the cost of going from one to another.
- estimate(): given two random points, what is the estimated cost of going from one to another.

