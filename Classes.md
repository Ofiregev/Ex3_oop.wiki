**UML diagram of the classes**

### Digraph class

 This class implements the GraphInterface.

 We decided to match this object with a dictionary data structure for saving all the data of the graph.

 each key is a node id and each value is a node data (e.g {0:(id: 0,  pos:(1,1,1))

 This class saves all the basic data about the inserted graph and it alloed for the user to add and remove edges and nodes.


***

### Node class

 Each node, without its id and position, has two dictionaries of edges.
 One- “inEdge” saves for every node the destination of the edge that goes from it and holds its weight.And the other one is “outEdge” that saves for every node the src of the edge that goes to it, and its weight.

***

### Edge class

The Edge object has 3 arguments:
The source node.
The destination node
The weight of the edge
Each edge is saved in the feet node and the fit dictionary (inEdge,outEdge..)


***

### GraphAlgo class

This class implements GraphAlgoInterface.

As we mention in the home page, it concluded all the algorithms that needed to be run on the graph.

The algorithms:

     ShortestPath-returns the shortest path fron node id1 to node id2 using Dijkstra’s Algorithm.

     TSP - finds the shortest path that visits all the nodes in the graph.

     centerPoint-finds the node that has the shortest distance to its farthest node


<a href="https://imgbb.com/"><img src="https://i.ibb.co/NWTbp12/Ex3UML.png" alt="Ex3UML" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'></a><br />



The green point represt the function from the feet interface and the clack ones represent the functions that added by us.



