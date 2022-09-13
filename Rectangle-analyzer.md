# Classes
NPoint class is a simple class to represent smallest building block - a point. 
NRectangle is a class that implements a rectangle with constructor and 3 requirement capabilities

# NRectangle Constructor

In order to define a rectangle, the caller must provide the following parameters to the constructor:
1. topLeft point coordinates (x and y)
1. width - delta on the x axis between bottom left and top right points of the rectangle
1. height - delta on the y axis between bottom left and top right points of the rectangle 

Width and heigh parameters must be greater than 0.

# NRectangle class methods implementation
## Intersection
### Contains is not intersection
It is not specified in the problem description if "contains" should be considered a case of intersection. For this implementation, contains is NOT considered intersection.
### Return value
It considers the result of intersection a rectangle as well and returns that in the <optional> wrapper. If optional variable doesn't have a value, it should be assumed two rectangles don't intersect
### Overflow
While all input parameters for a rectangle creation are int type, it is possible that the right X or top Y coordinate may overflow Int.MaxValue. Thus using long for actual coordinates and calculations.
## Contains
### Implementation only includes cases when rectangle is fully contained. If one of the sides "touches" the other rectangle, algorithm won't consider that a "containment".
## Adjacent
### The idea behind the implementation is such that a particular side of rectangle A can only be adjacent with 2 sides of the rectangle B. Algorithm checks all the permutations to see if one side is partially or fully contained within the respective side of another rectangle.

