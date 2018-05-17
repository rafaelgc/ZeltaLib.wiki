The AI module implements a search algorithm in the Pathfinding class that will allow you to find the shortest path between two points in a map.

Maps, and how the player moves on it, can vary greatly depending on our game. As you may expect, the zt::Pathfinding runs a generic algorithm, it will be your task to define the rules of the movement.

The map and the rules of the movement are defined inheriting from the zt::IGraph class. Once you have your class with your rules you pass it to the pathfinding algorithm and it will find the shortest path.

# GridGraph

Before implementing our own `IGraph` we are going to use an implementation called `zt::GridGraph`. This implementation will allow us to find the shortest path in grid-based maps like this:

![Grid](grid.png)

Green tiles represent grass (you can walk on them), browns represent mud (you can walk on them but it will be a greater effort), greys are solid tiles.

For simplicity, we will not use any graphics here, just the console. You can see the whole code in the folder `examples/ai/ex1-asar`.

First, we'll need this headers:

```cpp
#include <Zelta/AI/Pathfinding.hpp>
#include <Zelta/AI/GridGraph.hpp>
```

Now we have to define the map as a two-dimesional array of integers (well, we'll use a std::vector of `std::vector`s):

```cpp
std::vector<std::vector<int>> map = {
        { 1,  1, -1,  1,  1,  1,  1,  1 },
        { 1,  1, -1,  1,  1,  1,  1,  1 },
        { 1,  1, -1,  1,  5,  5,  5,  5 },
        { 1,  1, -1,  1,  1,  1,  1,  1 },
        { 1,  1, -1, -1,  1,  1,  1,  1 },
        { 1,  1,  1,  5,  1,  1,  1,  1 },
        { 1,  1,  1,  1,  1,  1,  1,  1 },
        { 1,  1,  1,  1,  1,  1,  1,  1 },
    };
```

The numbers represent the difficulty of traversing the cell. I've set 1s for the grass and 5s for the mud. The greater is the number, the greater is the difficulty. The -1 has a special meaning: it will represent solid tiles.


Let's create an instance of zt::GridGraph passing our map as parameter and the zt::Pathfinding instance passing the GridGraph.

```cpp
zt::GridGraph graph(map);
graph.setNeighborhood(zt::GridGraph::Connections::EIGHT);
    

zt::Pathfinding<zt::GridGraphNode> pathfinding(graph);
```

We are ready to ask for a path. In this example, we'll be looking the path from the top left corner (0, 0) to the top right corter (7, 7). We have to call the `pathfinding.getPath(origin, destination)` method. Note that it can throw a exception if there is no path. 

```cpp
try {
    std::vector<zt::GridGraphNode> path = pathfinding.getPath(graph.at(0,0), graph.at(7, 0));

    // Print the path...
    
    
} catch (std::exception e) {
    std::cout << "No path found." << std::endl;
}
```

You may be wondering what is zt::GridGraphNode. It just represents a tile in our map. So the vector path contains the sequence of tiles from the origin to the destination.

It'd be nice to see the path in the console. To do so we're going to go through the `path` so we'll know the (x, y) positions of the tiles and we will mark those tiles in our original `map`.

```cpp
// Modify the array with the path and print it.
for (const zt::GridGraphNode& step : path) {
    map[step.y][step.x] = 0; // We'll mark with a 0 the path.
}

// Print the map.
for (auto& row : map) {
    for (auto& col : row) {
        if (col >= 0) std::cout << " ";
        std::cout << col;
    }
    std::cout << std::endl;
}

```

## Neighborhood in GridGraph

The neighborhood defines to which tiles can you go from a given tile. GridGraph allows you to set two different neighborhood types:

- Four tiles: you can go up, down, left and right.

![Four connected](4-connected.png)

- Eight tiles: you can go up, down, left, right and to the diagonal tiles.

![Four connected](8-connected.png)

You can set the neighborhood by calling `graph.setNeighborhood(zt::GridGraph::Connections::EIGHT);` and `graph.setNeighborhood(zt::GridGraph::Connections::FOUR);`. The default value is `EIGHT`.

# Custom IGraph

If the GridGraph doesn't fit your needs you can implement your custom graph. In particular you'll have to implement your own node type and your own `zt::IGraph`.

## 1. Implementing your own node type

Our graph (our map) is composed of nodes. In our GridGraph example we had a graph with 64 nodes (8x8) in which each node can be connected up to 8 nodes.
As you can expect, `zt::Pathfinding` algorithm needs to manipulate those nodes and, to do so, it must 'understand' some properties of the nodes. Keep in mind that the algorithm is generic, it knows **nothing** about your nodes: they represent a one-dimesional point? 2-dimensional? Three? No idea.

So, to get to the point, you have to implement a class and define **two operators**:

-Operator **`==`**: this operator must return `true` when two nodes are the same. Given two nodes, how can we check that? This is a trivial question. For example, our GridGraphNodes represent a 2-dimensional point, how can we check two nodes are the same? By comparing their coordinates:

```cpp
class GridGraphNode {
    private:
        int x, y;
    public:
        GridGraphNode() : x(-1), y(-1) { }
        GridGraphNode(int cost, int x, int y) : cost(cost), x(x), y(y) {
        }

        bool operator==(const GridGraphNode& other) const {
            return x == other.x && y == other.y; 
        }

        // More code...
```

-Operator **`<`**: you may be asking why you have to implement the less than operator. What's its meaning in a node context? In short, zt::Pathfinding use `std::set`s to store your nodes and it forces you to implement that operator. So you have to establish a criterion to order the nodes but the order, by itself, does not represent anything.

So let's establish a criterion to compare two ('this' and 'other') 2-dimensional:

    - If this->x is less than other.x then this node is systematically smaller (`return true`).
    - If this->x is greater than other.x then this node is systematically bigger (`return false`).
    - If this->x is equal to other.x then...
        - If this->y is less than other.y then this node is smaller (`return true`).
        - If this->y is greater than other.y then this node is bigger (`return false`).
        - If this->y is equal to other.y then both nodes are equal (this->x == other.x and this->y == other.y). Since this is *not* smaller, we `return false`.

This is could be the implementation:

```cpp
    bool operator<(const GridGraphNode& other) const {
        if (x < other.x) return true;

        if (x > other.x) return false;
        
        // x == other.x
        if (y == other.y) return false;

        return y < other.y;
    }
```

## 2. Implementing your own IGraph

Thanks to our implementations of the equal and less than operators zt::Pathfinding will understand a little bit about our nodes. But we still have to explain how our graphs are. What nodes can I reach directly from a given one? How hard is it? We have to answer that questions by inheriting from `zt::IGraph`.

`zt::IGraph` declares three methods that you'll have to implement:


- `getAdjacents()`: given a node in your graph, what other points can you reach in 'one step'?
- `cost()`: given two adjacent points, what is the cost of going from one to another.
- `estimate()`: given two random points, what is the estimated cost of going from one to another.