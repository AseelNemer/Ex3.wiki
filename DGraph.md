# About DGraph
DGraph implemet the interface graph.                                                                                 
DGraph contain the [node](https://github.com/AseelNemer/Ex3/wiki/Node) in hashmap and the [edge](https://github.com/AseelNemer/Ex3/wiki/EdgeData) in another hashmap(each hashmap for every one ).

# Constructor
* DGraph(): Default Constructor that init new hashmap for node and new hashmap for edges both of them are empty.
## DGraph Methods:
* getNode(int key):return the node_data by the node_id,
param key - the node_id
return the node_data by the node_id, null if none.
* getEdge(int src, int dest):return the data of the edge (src,dest),
null if none.
param src
param dest
* addNode(node_data n):add a new node to the graph with the given node_data.
if the node n is null the method return null
Throws RuntimeException if the node is already existed.
* connect(int src, int dest, double w):Connect an edge with weight w between node src to node dest.
Note: this method should run in O(1) time.
@param src - the source of the edge.
@param dest - the destination of the edge.
@param w - positive weight representing the cost (aka time, price, etc) between src-->dest.
Throws Runtime Exception if the graph dont contain the src or dest.
* getV():This method return a pointer (shallow copy) for the
	collection representing all the nodes in the graph. 
	Note: this method should run in O(1) time.
	return Collection<node_data>
* getE(int node_id):	 * This method return a pointer (shallow copy) for the
	 collection representing all the edges getting out of 
	 the given node (all the edges starting (source) at the given node). 
	 Note: this method should run in O(1) time.
	return Collection<edge_data>
* removeNode(int key):Delete the node (with the given ID) from the graph -
	 and removes all edges which starts or ends at this node.
	 This method should run in O(n), |V|=n, as all the edges should be removed.
	 return the data of the removed node (null if none). 
	 param key
throw new IllegalArgumentException if the graph doesnt contain the node.
* edge_data removeEdge(int src, int dest):
	 * Delete the edge from the graph,
	 * Note: this method should run in O(1) time.
	 * @param src
	 * @param dest
	 * @return the data of the removed edge (null if none).
* nodeSize(): return the number of vertices (nodes) in the graph.
	 * Note: this method should run in O(1) time. 
* edgeSize():  return the number of edges (assume directional graph).
	 Note: this method should run in O(1) time.
* getMC(): return the Mode Count - for testing changes in the graph.