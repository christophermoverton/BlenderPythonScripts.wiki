   A Complex as I have understood it, or at least in so far as the arrangement for this algorithm is purposefully designed around creating a graph that is set about 'labeled' inter nodal relationships.  This type of Graph, for instance, does not include information like positions of a node at a given location, but abstractly relates inter nodal positions instead by neighboring connections, and whether or not a node is defined 'interior' versus 'exterior'.  An 'interior' node by definitions in terms of labeling, is given by cycle completion.  That is, the end point neighbor node is connected to beginning neighbor node of a sub arc neighbors set.  In the labeling of such Complex, all nodes are not only then defined by neighbor nodes, but are semi cycle/ full cycle ordered, meaning that all sub cycles (or sub arcs) are ordered.  Thus a sub cycle or sub arc of node n1 defined by nodes a1,a2,a3,a4 means we can not only form the individual triangles a1,n1,a2 , ...,a3,n1,a4 but also that a1 is connected to a2 is connected a3 and so forth.  Thus it is expected that outside of the sub cycle /sub arc boundaries that all other points are ordered connected.  Implicit to this labeling definition any sub arc that is not closed is not a 'complete' cycle.  

Other thoughts on the Complex as I have understood it.  The labeled relationship between nodes are such that any defined complex can easily be translated, scaled, or rotated and this does not effect the complex, or in other words, the complex itself remains invariant under all possible geometric transformations.  Again position of the nodes are irrelevant in so far as the definition of the Complex, or at least the Complex is full abstracted from any particular size and shape properties...however, I mention there is a slight modification to this notion in that we do designate a to any 'exterior' node for the purposes of another algorithm an 'ideal' size candidate for approximation purposes, but this may not be explicitly required by the general definition of the Complex here as applied for its intended purpose which is for use in the Circle Pack algorithm.    

This type of Graph abstraction is particularly useful to us, since the Circle Pack algorithm, examines both an idealized supplied 'circle radius' for exterior nodes, and then uses then in determining the relationship between all other nodes in so far as were such nodes would be positioned.  

Now getting into my Simple Complex Generator, and keeping in mind explanations above, I've approached this problem from the standpoint say of using base or 'primitive' polyhedra types and bonding any family of base types together to form a larger complex design while using the abstraction of Complexes in so far as arranging these bonds together.  The Simple generator, also makes use of randomly constructing bonds, but providing additional definitions which might change the number of bonds that should occur.  

So I provide another definition important to the notion of Simple versus Non-Simple Complex types.  A Simple Complex is given by a base order Complex.  That is, a 3 Complex is a triangle, a 4 Complex is a square, a 5 Complex a pentagon, and so forth.  Where a Complex is defined simple means that it is neither further reducible for a given type.  On the other hand a Non Simple Complex is one that is composite or further reducible by any particular group of defining base types.  In the labeling design of a given Complex type we not only track composite (Simple) versus non-composite (Non Simple) types by adding a third label heading for the nodes of such complex, for inter Simple bond order type nodes with reserved 'identifier' this is typically zero its type identifier position.  

I've also included some added requirements for bonds, that is, all bonds between Simple versus Non-Simple Complexes must be 2 or higher (meaning two or more nodes inter connected).  

In the randomizing process for bond types, there are 2 or 3 order bonds typically required.  However, this requirement is given to additional higher bond requirements if any end point nodes of such bond order list are inter Simple bond order nodes we automatically require higher order bonding by including an adjacent neighbor (not already in the list of bonds) to be bond/welded between such Complexes.

It is implicitly assumed, that no 'exterior' node can be an inter Simple bond order node and have neighboring 'exterior' nodes that are likewise the same.  I've mostly approached this problem from the standpoint of composite complexes having the potential property of non convexity versus being convex.  For instance, the base Complex is convex by design, but any composite Complex is not, and thus has point specifically at the inter Simple connectivity regions of such composite Complex.  Two Hexagonal complexes , for instance, joined having 2 exterior inter Simple bond order nodes Where if we had joined another Simple Hexagonal Complex fastening to either such node could be defined by a triple order bond.  Technically, however, while I've thought of this problem by example, it seems likely that defining Convex or Non Convex any given Complex as not necessary.  I've just approached this for the purpose of a specific type of bond order modeling design for random Complex generation.  This bond order type requirement, for instance, may not be required for a base 4 Complex (that is, a square for example) can have composite arrangements where inter Simple order boundaries do not define 'non Convex' structures, and that one can supply another base Simple Complex to such composite Complex that need only 2 bond requirements, but then certain 3 Simple Complex arrangement would have at least 1 inter Simple order bond node where an order 3 type bond is required (that is, where building a non convex polyhedra)...this is likely to occur where the Composite Complex can not characteristically be described abstractly in the same way as a Simple form (that is, in removing all nodes) in describing such geometric shape.  Thus if we supplied the definition that an original base complex is Convex, then its composite form which may or may not be convex is not always given to be through composite adding a Non Convex structure.  Thus it seems there may be something of a supplied care in so far as the consideration for rules here.  The Hexagonal Complex by composite arrangement is supplied generally a symmetry were this rule seems to work, and is generally where I've kept myself restricted in so far as consideration of base Simple Complexes and composites.  While it seems any bond order requirement of this type, especially useful in preserving the structural integrity the composite of simple Complexes, must have other associative properties necessary relative to other Simple base N type Complexes

![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/ComplexComposite.jpg)

update 5/20/15:
  Seeing a bit of inspiration here.  I am considering adding another label type identifier to an attached family of nodes in a composite Complex.  One that is given by a base type heading, or its n-gon type classification.  The idea is that through a composite Complex one can discern the n gon type for a given node and where a bonding types potentially should differ.  There is also potentially another key type to be added to Base node pair which is given to the potential asymmetry of the given geometry.  An odd Simple Complex, for example, outside of the Simple 3 Complex is the Simple 5 Complex.  On the other hand, compared to the Simple 4 Complex (given its figured conception above is not the same in terms of rules if having made use of irregular Simple forms), the Simple 5 Complex in composite order should likely have the same rules applicable as in the case of hexagonal structure.  However, given any number of representations of composite Simple 5 Complexes and one should quickly see that the preservation of shape and form are unlikely.   Consider the example shown below...

![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/SimpleComposite2.jpg)


The figure below illustrates an example bonding
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/CompositeBonding.jpg)


update 5/26/15:  

Finally a more obvious overlooked point in the provided algorithm here is the bonding process in so far as providing the necessary Complex for the CirclePack algorithm.  A Complex which, for instance, might be defined as random double bonds, however, leaving base Complexes isolated in so far as interior nodes isn't sufficient for the CirclePack computation methods.  Namely, a Complex in according to the algorithm need be supplied such that interior nodes have connection to at least a unique interior node other than itself.  This means we actually need modify the double bond process so that we actually form of one of two different triple bond types, or better yet as I have done in this algorithm forcing all random bonds to be triple in nature which may consist randomly of two different potential types.  The two different triple bond types are given by a central node which is always shared between two Complexes, and two additional nodes which may or may not be shared.  One might think of the chemistry analogy here in so far as 'weak' versus 'strong' bonding process where exterior nodes themselves might be like electrically charged ions which may be considered preserved distinct in the bonding process or entirely shared between  compound complexes.  Generally the geometric procedure in terms of accounting could be one in the same.

Here's how to use the script with CirclePack.py in Blender:

At the moment I you'd have to invoke several execution calls to populate, for instance, what has been shown in the picture below.  At least I haven't at the moment made everything with the click of a keystroke convenient.  But the procedure goes as follows with your blender session open in console (you'd need to insert the path to files indicated below to your local machine in the '/path/to' section...I am running linux by the way so I think it windows it is something like '\\path\\to..' basically opposite of forward slash for pathing in python although its been awhile since I've last checked)

>> filename2 = "/path/to/BlenderPythonScripts/CirclePack.py"  

>> filename3 = "/path/to/BlenderPythonScripts/DrawCirclePack.py"  

>> filename4 = "/path/to/BlenderPythonScripts/SimpleComplex.py"  


Sequentially you'd execute filename4 first with  
 
>> exec(compile(open(filename4).read(), filename4, 'exec'))
  

at console.
  

Then at console create the object assignments if you like:  

>> interior1 = packs[0][0]  

>> exterior1 = packs[0][1]  


Then invoke the CirclePack algorithm at console with  


>> exec(compile(open(filename2).read(), filename2, 'exec'))  


While the CirclePack function is now loaded alongside internal use functions you still have to directly call the function in console:  


>> cpack = CirclePack(interior1,exterior1)  


Then finally if all is well, in console:  


>> exec(compile(open(filename3).read(), filename3, 'exec'))  


Once done you should have a figure of some sort.  You can change variables as I've specified in the program as necessary, these are declared at the outset of the program:  

ComplexSize, MaxBaseSize, CenterBase, VARIANCE, and BVariance.  


You'd need to use a CenterBase with a minimum setting 4 or greater since its representation as the 3 gon with node center is represents a base 4 complex. ﻿  
