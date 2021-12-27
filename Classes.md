in our project we run 4 main classes:  
### 1: Digraph class

 This class implements the GraphInterface.

it save every list of the vertexs that exist in the graph.   
We decided to match this object with a dictionary data structure for access to every node information with his exclusive key by O(1) Complexity.  
each key is a node id and each value is a node data (e.g {0:(id: 0,  pos:(1,1,1))  
This class saves all the basic data about the inserted graph and it alloed for the user to add and remove edges and nodes.


***

### 2: Node class
Node represent the details about each vertex.    
Each node contains:  
1) id (an int number)      
2) position (string: "x value, y value,z value")   
and has two dictionaries of edges:  
I)  “inEdge”: saves for every node the destination of the edge that goes from it and holds its weight.  
II) “outEdge”: saves for every node the src of the edge that goes to it, and its weight.    

each dictionary of the edge save the for other id node in the edge  and the weight of the edge 
(e.g Node 1 {3:4.56, 0:7.98})

***

### 3: Edge class

The Edge object has 3 arguments:  
The source node.  
The destination node.  
The weight of the edge.  
Each edge is saved in the fit node and the fit dictionary (inEdge,outEdge..)  


***

### 4: GraphAlgo class

This class implements GraphAlgoInterface.  

As we mention in the home page, it concluded all the algorithms that needed to be run on the graph.  

The algorithms:

1. [ShortestPath](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)- returns the shortest path from node id1 to node id2 using Dijkstra’s Algorithm.
(all The edge has positive values).

2. [TSP](https://en.wikipedia.org/wiki/Travelling_salesman_problem) - finds the shortest path that visits each node we get as input from the customer and returns to the start node.   
for each node we use Dijkstra’s Algorithm to find the short path for each other node.  
Then we use a greedy algorithm to find the next closest node from the list to move.  
we try every node from the list to be the first of the permutation and take the min weight permutations we discover.  


3. [centerPoint](https://en.wikipedia.org/wiki/Facility_location_problem)-  this algorithm finds the node that has the shortest distance to its farthest node
it will be called the center of the graph.  
To find this node we run over each node and find with the Dijkstra’s Algorithm the max weight path for the other node.  
it’s discover the node that has  this minimum path and define it the center of our graph


***
### 4: Tests class
we use unitest to check our functions about the graph, you can see our tests in this [Link](https://github.com/Ofiregev/Ex3_oop/tree/main/Tests)
### Uml Diagram

<a href="https://imgbb.com/"><img src="https://i.ibb.co/NWTbp12/Ex3UML.png" alt="Ex3UML" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'></a><br />



The green point represt the function from the fit interface and the clack ones represent the functions that added by us.



