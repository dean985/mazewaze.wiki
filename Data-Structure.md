# Data Structure
In our weighted directed graph we implemented and use three data structures:
1. NodeData
2. Edge
3. DGraph

## NodeData
NodeData implements the nodes in the graph. 
Each node has:
* Key - A non negative integer that contains the unique key of each node in the graph.
* Position - Using the Point3D class, contains location info of each node in 2D.
* Previous - Used by Dijkstra algorithm in order to determine the previous node's key in the route.
* Visited - Used by Dijkstra algorithm in order to determine whether this node has been 'visited' in the route.
* Adjacency - A Hash Table consisting of key value ordered pair describing <key of node, edge that exit that node>.
* Info - A string that can be added to explain further about the node.

## Edge
Edge implements the edges used in the weighted directed graph.
Each edge has:
* Dest - key of it's destination node.
* Src - key of it's source node.
* Weight - weight of node.
* Info - A string that can be added to explain further about the edge.

## DGraph
DGraph implements the weighted directed graph, using the Edge ans NodeData data structures.
A graph consists of:
* Changes - An integer counting the changes made to the graph since initialization.
* N - Number of nodes in the graph.
* E - Number of edges in the graph.
* Connectivity - A Hash Table that it's key-value pair are <node's key, NodeData>.

### Methods
1. `addNode` - Adds a node to the graph.
2. `connect` - Adding an edge to two existing nodes in the graph.
3. `getV` - Return a collection of all nodes in the graph.
4. `getE` - Return a collection of all edges in the graph.
5. `removeNode` - Removes a node from the graph.
6. `removeEdge` - removing an edge from the graph.
7. `clearGraph` - removing all nodes and edges from the graph, resulting an empty graph.
