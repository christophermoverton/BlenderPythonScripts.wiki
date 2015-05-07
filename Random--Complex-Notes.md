5/5/15  At the moment working on a random monotone polygon generator, although there additional work needed in this problem.  

The algorithms general working goes as follows:

1.  Generate a base primitive polygon type (3 vertices, 3 edges).
2.  While iterator continues until MaxSize number of sides have been generated for the n gon. 
3.  As 2. continues, we load the Q (queue) with the sides of the m gon (where m <= n) as we have cycled
    through all sides of the m gon.  This cyclically repeats until 2. condition is complete.  
4.  A subdivision x is chosen, and neighbor edge and points are determined, so that two neighboring points and edges are needed for a given edge subdivision.
5.  I have chosen at the moment (while having deficits to be worked on), a cubic interpolation method 
for smoothing the n polygon...or leading over repeat generations a smoother n gon for higher orders of n.  This however, does have requirements.  That we have 4 points for the set p given such that x0 = -1, x1 = 0, x2 = 1, and x3 = 2 on a given x interval.  In order to do this, I have chosen to re scale the set of points to 1/abs(minx-maxx) where minx and maxx are determined from the given interval.  This re scales maxx to maxx/(maxx - minx) or equals 1 + minx/(maxx-minx) which is 1 when translating all four points of set p leads to p2x = 1 and p1x = 0.  Then for p0 and p3 we determine both the slopes of respective edges in relation to p1, and p2, and then compute from point slope formula under scaling and translation x0 = -1 and x3 = 2 which given p0 and p3 for the desired set.  Once having the set p we then merely need supply the subdivision point x for the given edge interval.

The deficits of this algorithm occur where the incident angles for neighboring edges is greater than pi radians.  In this case, this can lead to edge curve concavity, while the inverse on the other side.  Higher orders of n typically produce n gons that are 'scimitar' shaped.  :)

Likely the resolution to this is angle testing neighboring edges and then using an alternate algorithm which reduces differences between edge neighbors with such higher angle differences (above pi radians).  

A simple method that I can think of for instance, may compute the centroid and the normal of an edge (simply - inverse of the slope of the edge).  
An outward extension from a given subdivision point increases the distance of such point relative the centroid of the m gon.   At this point I haven't considered any particular method which extends along the normal axis outward a desired metric, but I may consider for now something as simple as a length given by  
1/2 the distance of the edge, for example.  

update 5/7/15:

So I've managed to include a test (currently unused as I've been testing another algorithm sub part mentioned below) which determines whether or not a edge is good for cubic interpolation.  The idea goes as follows:  if a vertex of such edge and neighbors are such that such vertex is a relative x minimum or maximum, then a test is yielded positive for invalidating interpolation methods.  Pretty simple, but important since this tells that a relative x min or maximum between neighboring points means that an interpolated edge may yield a concavity result.  

The alternate method which is actually is easier to implement for building higher order n polygons computes the normal vector of a given edge, but this means that we have in order necessary elements for ensuring that our normal in the 2d plane is in the desired direction.  Namely:

1.  The walk direction of the primitive polygon is established clockwise at the outset.  That is, we used the unsigned area computation method (or cross product of ordered walk vertices of the polygon) in determining direction.  If it is that the walk direction is counter clock wise then we compute the inverse direction of such.  This is first vertex kept in position, plus reverse all remainders in the ordered list shown in code.
2.  With the ordered direction I've incorporated a list 'rotation heir' which tracks direction as we compute new edges and remove old ones.  We track direction by computing the nearest vertices to the parent orders of rotation heir hash set.  With this hash it is then an easy look up to ensure that direction on a given edge is always in the appropriate clockwise walk pattern.  Which means that the b-a vector is always in the clockwise where the edge (a,b) means that a is the start of the walk, and b is the end of the walk on such edge.  This means any positive angle rotation of such vector is away from the n-gons centroid and not towards, and this in turn means that we produce with any added vertex in the direction of such rotation vector that is non concave...this still doesn't solve the concavity problem in its fullest however.    

The goal that I am working towards...here one considered method for computing a triangulated subdivision of the n-gon, actually works by re scaling the set of vertices of the polygon, which retaining the original relation between vertices and their neighboring positions relative to the old set.  The idea is similar in some respects to the layered onion approach, except that one produces quad subdivision with each scaled set of added vertices, or in topological graphics related work, this is basically a scaled extrusion of points in building one set of faces to the next iteration.  There are some limitations and downsides to this however.  Once having a set of quad polygons in subdividing the given n gon area, as desired, then one can compute the triangulation of all such quads.  