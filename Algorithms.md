# Algorithms

In this program we implemented three algorithms in the field of Graph Theory, concerning weighted and directed graphs.
1. **Connected** - Checks whether this graph is connected.
2. **Shortest Path** - Finds the shortest path between two nodes on the graph.
3. **TSP** - Computes a relatively short route which visits each node specified via user input.

Now we will review each of them.

## Connected
This algorithm checks whether this is a connected graph. 
A graph is a connected graph if and only if there is a valid path from each node to another.

## Shortest Path
This algorithm finds the shortest path between a source node and a destination node, while implementing the Dijkstra algorithm. This algorithm can produce two values:
* **Distance** - By taking into account the weight of each edge in the graph.
* **Nodes Route** - Show the shortest route by an ordered set of nodes from _source node_ to _destination node_.

## TSP
This algorithm computes a relatively short route which visit each node , given a list of nodes in the graph. These rules apply :
* You can visit a node more than once in your route.
* It's not obligatory to return to the source node.


# About the Graph_Algo class
Graph_Algo is a class that contains a graph and several action or algorithms that can't be applied on it. Here we explained methods implemented in that class.
1. `init` - Initialize this set of algorithms on the graph.
2. `copy` - Performs a deep-copy of this graph.
3. `init (from file)` - Initialize this set of algorithms from a file.
4. `save` - Save this graph to a file.
5. `isConnected` - Return whether the graph is connected.
6. `shortestPathDist` - Returns the length of the shortest path between source node to destination node.
7. `shortestPath` - Returns the the shortest path between source node to destination node - as an ordered List of nodes.
8. `TSP` - Computes a relatively short route which visit each node , given a list of nodes in the graph.

