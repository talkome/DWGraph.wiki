DWGraph_DS
==========
Field Details
## Nodes
public java.util.HashMap<java.lang.Integer,​node_data> Nodes
## Edges
public java.util.HashMap<java.lang.Integer,​java.util.HashMap<java.lang.Integer,​edge_data>> Edges
Constructor Details
## DWGraph_DS
public DWGraph_DS()
## DWGraph_DS
public DWGraph_DS​(java.util.ArrayList<NodeData> nodes,
java.util.ArrayList<EdgeData> edges)
Method Details
## addNode
public void addNode​(node_data n)
adds a new node to the graph with the given node_data. Complexity: O(1).
Specified by:
addNode in interface directed_weighted_graph
Parameters:
n -
## getNode
public node_data getNode​(int key)
returns the node_data by the node_id,
Specified by:
getNode in interface directed_weighted_graph
Parameters:
key - - the node_id
Returns:
the node_data by the node_id, null if none.
## getEdge
public edge_data getEdge​(int src,
int dest)
returns the data of the edge (src,dest), null if none. Complexity: O(1).
Specified by:
getEdge in interface directed_weighted_graph
Parameters:
src -
dest -
Returns:
## connect
public void connect​(int src,
int dest,
double w)
Connects an edge with weight w between node src to node dest. Complexity: O(1).
Specified by:
connect in interface directed_weighted_graph
Parameters:
src - - the source of the edge.
dest - - the destination of the edge.
w - - positive weight representing the cost (aka time, price, etc) between src-->dest.
## clear
public void clear()
Resets the graph vertices data
## toString
public java.lang.String toString()
Display DWGraph
Overrides:
toString in class java.lang.Object
Returns:
DWGraphs display
## getV
public java.util.Collection<node_data> getV()
This method returns a pointer (shallow copy) for the collection representing all the nodes in the graph. Complexity: O(1).
Specified by:
getV in interface directed_weighted_graph
Returns:
Collection
## getV
public java.util.Collection<node_data> getV​(int node_id)
The method returns a collection containing all the nodes connected to node_id. Complexity: O(k) - hash map access complexity is O(1) k which represents the degree of node_id.
Parameters:
node_id - the key(id) of the node.
Returns:
Collection.
## copy
public directed_weighted_graph copy()
Returns a copy of the graph
Returns:
graph's copy
getTransposeGraph
public directed_weighted_graph getTransposeGraph()
create a transpose graph
Returns:
## getE
public java.util.Collection<edge_data> getE​(int node_id)
This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node Note: all the edges starting (source) at the given node. Complexity: O(k), k = collection size.
Specified by:
getE in interface directed_weighted_graph
Returns:
Collection
removeNode
public node_data removeNode​(int key)
Deletes the node (with the given ID) from the graph - and removes all edges which starts or ends at this node. Complexity: O(V.degree).
Specified by:
removeNode in interface directed_weighted_graph
Parameters:
key -
Returns:
the data of the removed node (null if none).
## removeEdge
public edge_data removeEdge​(int src,
int dest)
Deletes the edge from the graph, Complexity: O(1).
Specified by:
removeEdge in interface directed_weighted_graph
Parameters:
src -
dest -
Returns:
the data of the removed edge (null if none).
## nodeSize
public int nodeSize()
Returns the number of vertices (nodes) in the graph. Complexity: O(1).
Specified by:
nodeSize in interface directed_weighted_graph
Returns:
nodesTotal
## edgeSize
public int edgeSize()
Returns the number of edges (assume directional graph). Complexity: O(1).
Specified by:
edgeSize in interface directed_weighted_graph
Returns:
edgesTotal
## getMC
public int getMC()
Returns the Mode Count - for testing changes in the graph.
Specified by:
getMC in interface directed_weighted_graph
Returns:
MC
## hashCode
public int hashCode()
Overrides:
hashCode in class java.lang.Object
## equals
public boolean equals​(java.lang.Object o)
This Method checks if the given graph is equals to the current graph
Overrides:
equals in class java.lang.Object
Parameters:
o - a graph
Returns:
true if both of the graphs are equals or false if not