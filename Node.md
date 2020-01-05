#Node Constructor
* node(node_data n): initialize node to be the same as node_data n.
* node(Point3D p): initialize node by location 
param p is the location where we want the node to be. 
* node(int key,Point3D location): initialize the node by giving key and  specific location.
* node(int key,Point3D location,double weight,int tag):initialize the node by giving key location weight and tag.

 # The Class Of Node Methods
*  ****getKey():**** Return the key (id) associated with this node.
* **getLocation():** Return the location (of applicable) of this node, if
	  none return null.
* **setLocation(Point3D p):** Allows changing this node's location.
param p - new new location  (position) of this node.
* **getWeight():** Return the weight associated with this node.
* **setWeight(double w):** param w - the new weight.
* **getInfo():** return the remark (meta data) associated with this node.
* **setInfo(String s):** Allows changing the remark (meta data) associated with this node.
* **getTag():** Temporal data (aka color: e,g, white, gray, black) 
	  which can be used be algorithms 
* **setTag(int t):**  Allow setting the "tag" value for temporal marking an node - common 
	 practice for marking by algorithms.
	 param t - the new value of the tag
