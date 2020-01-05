# Edge Constructors
* EdgeData(): creating edge with new source and new destination and weight setted to zero.
* EdgeData(node_data s,node_data d,double w,int t):initialize the edge with the values that given from the user.
* EdgeData(EdgeData e):initialize this edge to be the same like the edge e that given as parameter from the user.
# Methods Of The Edge
* getSrc():Return The id of the source [Node](https://github.com/AseelNemer/Ex3/wiki/Node) of this edge.
* getDest():Return The id of the destination node of this edge.
* getWeight():return the weight of this edge (positive value).
* getInfo(): return the remark (meta data) associated with this edge.
*setInfo(String s):Allows changing the remark (meta data) associated with this edge.
*getTag(): Temporal data (aka color: e,g, white, gray, black) 
	which can be used be algorithm.
* setTag(int t):Allow setting the "tag" value for temporal marking an edge - common 
	 practice for marking by algorithms.
	 param t - the new value of the tag
* toString():return the edge as string Out of shape : (src,dest)