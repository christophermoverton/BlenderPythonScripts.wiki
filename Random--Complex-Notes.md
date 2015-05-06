5/5/15  At the moment working on a random monotone polygon generator, although there additional work needed in this problem.  

The algorithms general working goes as follows:

1.  Generate a base primitive polygon type (3 vertices, 3 edges).
2.  While iterator continues until MaxSize number of sides have been generated for the n gon. 
3.  As 2. continues, we load the Q (queue) with the sides of the m gon (where m <= n) as we have cycled
    through all sides of the m gon.  This cyclically repeats until 2. condition is complete.  
4.  A subdivision x is chosen, and neighbor edge and points are determined, so that two neighboring points and edges are needed for a given edge subdivision.
5.  I have chosen at the moment (while having deficits to be worked on), a cubic interpolation method 
for smoothing the n polygon...or leading over repeat generations a smoother n gon for higher orders of n.  This however, does have requirements.  That we have 4 points for the set p given such that x0 = -1, x1 = 0, x2 = 1, and x3 = 2 on a given x interval.  In order to do this, I have chosen to re scale the set of points to 1/abs(minx-maxx) where minx and maxx are determined from the given interval.  This re scales maxx to maxx/(maxx - minx) or equals 1 + minx/(maxx-minx) which is 1 when translating all four points of set p leads to p2x = 1 and p1x = 0.  Then for p0 and p3 we determine both the slopes of respective edges in relation to p1, and p2, and then compute from point slope formula under scaling and translation x0 = -1 and x3 = 2 which given p0 and p3 for the desired set.  Once having the set p we then merely need supply the subdivision point x for the given edge interval.

The deficits of this algorithm occur where the incident angles for neighboring edges is greater than pi radians.  In this case, this leads to one edge a given curve concavity, while the inverse on the other side.  Higher orders of n typically produce n gons that are 'scimitar' shaped.  :)

Likely the resolution to this is angle testing neighboring edges and then using an alternate algorithm which reduces differences between edge neighbors with such higher angle differences (above pi radians).  

A simple method that I can think of for instance, may compute the centroid and the normal of an edge (simply - inverse of the slope of the edge).  
An outward extension from a given subdivision point increases the distance of such point relative the centroid of the m gon.   At this point I haven't considered any particular method which extends along the normal axis outward a desired metric, but I may consider for now something as simple as a length given by  
1/2 the distance of the edge, for example.  