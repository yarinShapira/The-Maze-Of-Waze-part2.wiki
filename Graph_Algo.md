### This class represents the "regular" Graph Theory algorithms.

***

**Graph_Algo class methods:**

* init(graph g)- gets a graph and init the graph of this class with this graph.
* copy- returns a copy of the graph.
* init(String file_name)- gets a java stream file on a graph and init the graph of this class with it.
* save- This method saves the graph to a file.
* isConnected- This method returns true if there is a valid path from every vertex to every other vertex.
* shortestPathDist- This method returns the weight of the shortest path between two vertices (source and destination). If there isn't a path the function returns infinity.
* shortestPath- This method gets the source and destination vertices and returns the shortest path between them - as an ordered List of nodes.
* TSP- computes a relatively short path which visit each node in the targets List.   
Note: this is NOT the classical traveling salesman problem, as you can visit a node more than once.