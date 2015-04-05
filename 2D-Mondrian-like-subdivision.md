Algorithm flow.  This subdivision method actually creates a given user Mondrian like space, but does not actually subdivide a given mesh selection area.  

Albeit having written this for creating a subdivision, for instance, using three randomly positioned subdivision node points, this should in theory be extendable to the generalized n node points case.  

First to assign to nodes by position.
Second rank ordering nodes by x and y axis respectively.
Third to check on the subdivision grid all other intersection points (outside of the grid boundaries) for crossings. 

Here are models depicting crossings checks:
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Mon1.jpg)
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Mon2.jpg)
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Mond3.jpg)