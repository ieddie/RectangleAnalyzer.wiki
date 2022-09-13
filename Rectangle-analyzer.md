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
It is not specified in the problem description if "contains" is a case of intersection. For this implementation, contains is NOT considered intersection.