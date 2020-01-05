# About Graph_algo
* graph algo implement the interface graph_algorithms and Serializable                                                                  
Graph_algo class have graph g as class field for each graph algo class 
* graph algo help us to compute such algorithms on graph 
## Constructor
* Graph_Algo(): Default Construnctor the init the graph of the class by new graph ;
### Graph_Algo Methods
* init(graph g):Init this set of algorithms on the parameter - graph.
* graph copy(): Compute a deep copy of this graph.
*init(String file_name):Init a graph from file (Serializable )                                                       
1. throws IOException                                                                                                        
2. throws ClassNotFoundException 
* save(String file_name):Saves the graph to a file.(Serializable )
1. throws IOException 
* isConnected(): * Returns true if and only if (iff) there is a valid path from EVREY node to each
 * other node. NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).

* shortestPathDist(int src, int dest):	 * returns the length of the shortest path between src to dest
	 * @param src - start node
	 * @param dest - end (target) node
	1.  throw new IllegalArgumentException if src or dest is not existed on graph
* shortestPath(int src, int dest):	 * returns the the shortest path between src to dest - as an ordered List of nodes:
	 * src--> n1-->n2-->...dest
	 * see: https://en.wikipedia.org/wiki/Shortest_path_problem
	 * @param src - start node
	 * @param dest - end (target) node
1. throws  IllegalArgumentException if src or dest is not existed on graph
* TSP(List<Integer> targets):	 * computes a relatively short path which visit each node in the targets List.
	 * Note: this is NOT the classical traveling salesman problem, 
	 * as you can visit a node more than once, and there is no need to return to source node - 
	 * just a simple path going over all nodes in the list. 
	 * @param targets
1. throws  RuntimeException