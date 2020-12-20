DWGraph_Algo
============
Constructor Details
===================
DWGraph_Algo
public DWGraph_Algo()
DWGraph_Algo
public DWGraph_Algo​(directed_weighted_graph g)

Method Details
==============
## init
public void init​(directed_weighted_graph g)
Init the graph on which this set of algorithms operates on.
Specified by:
init in interface dw_graph_algorithms
Parameters:
g -
## getGraph
public directed_weighted_graph getGraph()
Return the underlying graph of which this class works.
Specified by:
getGraph in interface dw_graph_algorithms
Returns:
## copy
public directed_weighted_graph copy()
Compute a deep copy of this weighted graph.
Specified by:
copy in interface dw_graph_algorithms
Returns:
## isConnected
public boolean isConnected()
Returns true if and only if (iff) there is a valid path from each node to each other node.
Specified by:
isConnected in interface dw_graph_algorithms
Returns:
## shortestPathDist
public double shortestPathDist​(int src,
int dest)
returns the length of the shortest path between src to dest Note: if no such path --> returns -1
Specified by:
shortestPathDist in interface dw_graph_algorithms
Parameters:
src - - start node
dest - - end (target) node
Returns:
## shortestPath
public java.util.List<node_data> shortestPath​(int src,
int dest)
returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest Note if no such path --> returns null;
Specified by:
shortestPath in interface dw_graph_algorithms
Parameters:
src - - start node
dest - - end (target) node
Returns:
## save
public boolean save​(java.lang.String file)
Saves this weighted directional graph to the given file name - in JSON format
Specified by:
save in interface dw_graph_algorithms
Parameters:
file - - the file name (may include a relative path).
Returns:
true - iff the file was successfully saved
## load
public boolean load​(java.lang.String file)
This method load a graph to this graph algorithm. if the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one), in case the graph was not loaded the original graph should remain "as is".
Specified by:
load in interface dw_graph_algorithms
Parameters:
file - - file name of JSON file
Returns:
true - iff the graph was successfully loaded.
## loadFromFile
public boolean loadFromFile​(java.lang.String file)
## toString
public java.lang.String toString()
Overrides:
toString in class java.lang.Object