Algorithm flow.  This subdivision method actually creates a given user Mondrian like space, but does not actually subdivide a given mesh selection area.  

Albeit having written this for creating a subdivision, for instance, using three randomly positioned subdivision node points, this should in theory be extendable to the generalized n node points case.  

First to assign to nodes by position.
Second rank ordering nodes by x and y axis respectively.
Third to check on the subdivision grid all other intersection points (outside of the grid boundaries) for crossings. 

Here are models depicting crossings checks:
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Mon1.jpg)
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Mon2.jpg)
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Mond3.jpg)

**Rules for crossing**
* Node have crossing precedent.
* An edge starting from a crossing node, does not have an edge terminating on a non passing neighbor crossing node, but may pass into a crossing node if positive for crossing, or in other words, all edges starting from a crossing node may not have a 4 direction radial pattern but instead contingent on the neighboring crossing positives assigned.
* Crossing nodes and nodes alike have boundary clearance direction leeway.  Meaning we can draw a subdivision edge in the direction of the nearest boundary, as long as such boundary is on a neighboring position/point.
* All edges starting from a node have 4 directions, and terminate on crossing nodes whether positive or negative for crossing.