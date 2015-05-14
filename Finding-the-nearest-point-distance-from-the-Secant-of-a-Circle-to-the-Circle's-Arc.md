   The following diagram illustrates the problem and a given solution to this problem
![](https://github.com/christophermoverton/BlenderPythonScripts/wiki/Geometry1.jpg)


While 2 solutions are yielded in such case, we choose the minimum distance given from either solution.

The geometric diagram actually is illustrated for the purpose of another problem here which is given a secant of three intersecting secants forming a triangle also yielding a Circumcircle find the nearest distance for a given point P on the secant to Circle.  

The procedural method in pseudo code goes as follows:

1.  Translate all points (relevant) of the circle to the circle's center C.  That is, using translation = circle center x and circle center y.  

xtranslate = x - Cx  

ytranslate = y - Cy  


2.  Compute the slope of QS (shown in diagram),  

slope = (Qy-Sy)/(Qx-Sx)  
  
3.  Compute the arc tangent of the slope of QS  

theta = arctan(slope)+Pi/2 radians

4.  Rotate coordinates withe rotation matrix using theta and also record -theta for inverse coordinate transformation.  

Alternately the formula of rotation of coordinates is given by (from steps above):  

xrotate = xtranslate x cos(theta) - ytranslate x sin(theta)  

yrotate = xtranslate x sin(theta) + ytranslate x cos(theta)  


You only need to compute the rotation of coordinates on the coordinate P (in diagram).

5. Compute Vy' using formula +/- (R^2-x^2)^1/2 where R is the radius of the circle.  

Compute two solutions  setVy' = +/- (R^2-xrotate^2)^1/2}.  

Then compute distance of setVy' relative P and choose Vy' = min{distance(setVy')}  

6.
Vx' = xrotate  

Vy' from step 5    


7.  Now convert V back to the original coordinate axis.  

Vx = Vx' x cos(-theta)-Vy' x sin(-theta)  

Vy = Vx' x sin(-theta)+Vy' x cos(-theta)  


8.  Inverse translate coordinates back to the original non translated coordinate system.  

Vx = Vx + Cx  

Vy = Vy + Cy  
