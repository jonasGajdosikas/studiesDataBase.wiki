[source video](https://youtu.be/ajv46BSqcK4)
## What is GJK?
The Gilbert Johnson Keerthi algorithm is an algorithm to determine whether two shapes intersect
### observation 1
A shape can be either convex or concave. Because convex shapes are really hard, and because every concave shape can be defined as a sum of convex shapes, we will solve the problem for concave shapes by dividing it into convex shapes.
### observation 2
If we define the two shapes as infinite sets of points, we can say the two shapes intersect if they have a point in common, or if the difference between some point in shape A and some point in shape B is the origin.
### Minkowski sums/differences
The Minkowski sum (difference) of two shapes is the set of all sums (differences) from all points in shape A with all points in shape B.    
Minkowski differences have two useful properties for us:
1. the Minkowski difference of two convex shapes is convex
2. the Minkowski difference of two intersecting shapes contains the origin  
These two properties are useful because if we can find 3 points in the difference that form a triangle containing the origin, then by it's convexity the difference contains the origin and therefore the two shapes intersect. (more specifically, rather than a triangle, we would use an _n-simplex_, the simplest shape in n dimensions that is guaranteed to enclose a point in n dimensions)
### support functions
To iteratively (try to) build a polygon containing the origin we don't need to calculate the Minkowski difference: we only need to have it's __support function__. A support function is a function that gives us a point that is furthest in a certain direction. It is useful, because it creates a simplex with maximum area, therefore finishing the algorithm quickly.  
In case of the Minkowski difference, the support function is the support function of shape A evaluated in the direction minus the support function of shape B evaluated in the opposite direction: `Sm(d) = Sa(d) - Sb(-d)`.
### finding the simplex
If we have two points, we can find a perpendicular to the line connecting them in direction of the origin. Using the support function, we can find a third point in the direction of the perpendicular. afterwards it's just looping the following steps:
` if the point we got doesn't go further than the origin, the shapes don't intersect  
if the origin is inside the triangle, the shapes intersect
otherwise we choose the line closest to the origin, remove the point not on the line and get the next point by evaluating the support function in the direction of the perpendicular on the side with the origin`