EdgeData
========
Constructor Details
===================

* EdgeData
public EdgeData​(int src,
int dest,
double weight)
* EdgeData
public EdgeData​(EdgeData other)

Method Details
==============
## toString
public java.lang.String toString()
Print edge display
Overrides:
toString in class java.lang.Object
Returns:
edge display
## toJSON
public org.json.JSONObject toJSON()
## getSrc
public int getSrc()
The id of the source node of this edge.
Specified by:
getSrc in interface edge_data
Returns:
## getDest
public int getDest()
The id of the destination node of this edge
Specified by:
getDest in interface edge_data
Returns:
getWeight
public double getWeight()
Specified by:
getWeight in interface edge_data
Returns:
the weight of this edge (positive value).
## getInfo
public java.lang.String getInfo()
Returns the remark (meta data) associated with this edge.
Specified by:
getInfo in interface edge_data
Returns:
## setInfo
public void setInfo​(java.lang.String s)
Allows changing the remark (meta data) associated with this edge.
Specified by:
setInfo in interface edge_data
Parameters:
s -
## getTag
public int getTag()
Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms
Specified by:
getTag in interface edge_data
Returns:
## setTag
public void setTag​(int t)
This method allows setting the "tag" value for temporal marking an edge - common practice for marking by algorithms.
Specified by:
setTag in interface edge_data
Parameters:
t - - the new value of the tag
hashCode
public int hashCode()
Overrides:
hashCode in class java.lang.Object
## equals
public boolean equals​(java.lang.Object o)
Overrides:
equals in class java.lang.Object