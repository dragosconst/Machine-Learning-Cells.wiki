# The Cell class

The Cell class is supposed to be a class that encompasses all the relevant info of a cell and also handles the cell's drawing, collision etc. In other words, it contains both the Graphics-related part of a cell and the Information-related part. At the moment(13.09.2019), it only contains data relevant for the Graphics part, since the work on the A.I. has not even started yet.

***
## The methods of the Cell class so far are:
Note this might not be the exact order they appear in the Cell class, any rearrangement I've made should have a reason behind it(ie more logical grouping, functions that are related etc)
* \_\_init\_\_(app)
* _chooseShape()
* _chooseNumberOfCircles()
* _nearestPoint(point, line)
* _disToLine(point, line)
* _checkSideCircle(side)
* _makeCircle(side, sidex, sidey, opsidex, opsidey, radius)
* _prepCircles(sideLen, soFar, app)
* _chooseRadius(side, sidex, sidey, opsidex, opsidey, coords)
* _resetCoords(sidex, sidey, opsidex, opsidey, side, radius, coords = None, newCoords = None)
* _checkCircleColl(radius, circle, opCircle)
* _chooseCoords(side)
* _chooseCoordsSquareOrRect(side, radius)
* _chooseRadiusSquareOrRect(side, sidex, sidey, opsidex, opsidey, coords)
* _resetCoordsSquareOrRect(sidex, sidey, opsidex, opsidey, side, radius, coords = None, newCoords = None)
* _chooseCoordsRhomb(side, radius)
* _chooseRadiusRhomb(side, sidex, sidey, opsidex, opsidey)
* _resetCoordsRhomb(side, radius, coords, newCoords)
* _getRhombPoints()
* _getRhombLines()
* _smallestDistRhomb(point, side)
* _createShape(scene, view)
* _createRhomb(scene, view)
* _createRect(scene, view)
* _createSquare(scene, view)

***
Oh boy, these sure look like a lot of methods. And to think that I haven't listed any of the class\object variables! Don't worry yet, though, because, before diving right into explaining every method individually, I will attempt to explain the logic behind the Cell class(right now, it's just the Graphics-related part).

# The internal logic of the Cell
By internal logic, I mean the way the class objects function by themselves, ie irrelevant of any external conditions. This refers to, mainly, the initial drawing of the cell. You could think of it as the _initialization process_ of the  class.
## Table of contents:
0. [**What does it do exactly?**](#0-What-does-it-do-exactly)
1. [**The initial position of the Cell**](#1-the-initial-position-of-the-cell)
2. [**The Base Shape of the Cell**](#2-The-Base-Shape-of-the-Cell)
3. [**The encoding of the Base Shape and semi-circles**](#3-The-encoding-of-the-Base-Shape-and-semi-circles)
4. [**The area, angle and other randomly chosen variables**](#4-The-area-angle-and-other-randomly-chosen-variables)
5. [**Creating the Base Shape**](#5-Creating-the-Base-Shape)
6. [**Creating the semi-circles**](#6-Creating-the-semi-circles)
    * [**6a. The recursive call**](#6a-The-recursive-call)
    * [**6b. Choosing the coordinates for the semi-circles**](#6b-Choosing-the-coordinates-for-the-semi-circles)
    * [**6c. Choosing a value for the radius**](#6c-Choosing-a-value-for-the-radius)
    * [**6d. Finally creating the semi-circles**](#6d-Finally-creating-the-semi-circles)
7. [**Creating and drawing the Final Item**](#7-Creating-and-drawing-the-Final-Item)
### 0. What does it do exactly?
The purpose of the initialization process is, first and foremost, to draw a cell, which is, to say, a geometric shape, of a given area. Now, this could obviously be easily handled by making the cell look like a square, or a circle, or some image that gets resized in order to match the given area and so on and so fort, but this would make all cells look very similar(and boring). Therefore, in order to give them a more unique shape, while maintaining the given area, the algorithm makes use of the following observation: if there is, say, a square piece of paper, from which we cut a semi-circular area, and we afterwards stick this(the semi-circular area) to any other side of the piece of paper, the newly obtained shape keeps the area of the original square.  
This simple observation is then applied to squares, rectangles and rhombuses and, hopefully, manages to generate fairly unique-looking shapes.  
![example](https://user-images.githubusercontent.com/38582034/64920806-37214580-d7c4-11e9-8596-f229795a17be.png)  
This image shows an example of the algorithm described earlier, the blue shape has the same area as the initial rectangle.  
The following sections should give a clear insight on how this is achieved, by detailing the whole process step by step.
### 1. The initial position of the Cell
Right now, the top-left point of the cell is assumed to be (300, 300), for debugging purposes, but there will be added some way of choosing a suitable randomish position later on.
### 2. The Base Shape of the Cell
The term "Base Shape", which will often be used later on in the wiki and in the code, refers to the initial shape from which the Cell is drawn, which could be a square, a rectangle or a rhombus. The method _\_chooseShape()_ handles this choice, by choosing a random whole number in the [1, 3] interval. The signification of each number is given by the **BaseShape enum class**: the Square has the value 1, the Rectangle has the value 2 and the Rhombus has the value 3. This class is used mainly to avoid [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) in the code. 
### 3. The encoding of the Base Shape and semi-circles
Throughout the code, I've used a certain encoding for the Base Shape's sides and points, by assigning certain numbers to each sides. The following pictures show the encoding(it has been assumed that the top-left corner of each photo would be the (0,0) point in the [Qt coordinate system](https://doc.qt.io/qt-5/qgraphicsscene.html)):
![encoding for a square or a rectangle](https://user-images.githubusercontent.com/38582034/64908331-47bfb600-d707-11e9-912f-dd4770c4c17b.png)
![encoding for a rhombus](https://user-images.githubusercontent.com/38582034/64908340-6b82fc00-d707-11e9-8e9f-6bb662313849.png)  
By the encoding of semi-circles, I'm referring to the "outer" and "inner" naming I will be using later on in the wiki.
The outer semi-circle is never contained within the Base Shape, while the opposite is true for the inner circle.  
![circle naming](https://user-images.githubusercontent.com/38582034/64920273-43a29f80-d7be-11e9-9160-e20a67859524.png)  
The red circle is an outer semi-circle and the green semi-circle is its corresponding inner circle. Outer and Inner semi-circles are always drawn in pairs.
### 4. The area, angle and other randomly chosen variables
Right as an object of this class is created, there are chosen certain random values necessary for drawing a cell. The values are all set during the initialization, in order to ensure their constantness throughout the existence of the object. These values are:
* **the Area of a Cell** - right now, this is a value randomly chosen between 50000 and 100000, however, once the A.I. is done, it should be based on previous cell generations(this is the "surface" value from the A.I. model). It represents the area occupied by the Cell(in pixels, of course) in the [QGraphicsScene](https://doc.qt.io/qt-5/qgraphicsscene.html).
* **the Angle** -  this variable is only relevant for the rhombus. It represents the value of the angle under the [first point](#3-The-encoding-of-the-Base-Shape-and-semi-circles) of the rhombus(first point as denoted by the sides encoding we've used for this project) and it is a random value between 30 and 160 degrees.
* **the Multiplier** - this value is only relevant for rectangles. The height of the rectangle is determined by multiplying the value that a side of a square with the same area would have with the multiplier. Since it's chosen randomly between 0.37 and 0.8, it ensures that the height will be smaller than the width(as demonstrated by the equation below):
![maths](https://user-images.githubusercontent.com/38582034/64908482-6fb01900-d709-11e9-851a-6ed6824cb52d.png)
* **the baseShapeKey** - this value is the key of the Base Shape of the Cell, according to the encoding I've presented [earlier](#2-The-Base-Shape-of-the-Cell).
* **the number of circles** - this value, called _\_circNum_ in the code, represents the number of circles, or, better said, of _pairs of semi-circles_ drawn on the shape. Since it counts the semi-circles two by two, it is chosen between 1 and 2.

### 5. Creating the Base Shape
The method that handles the creation process is _\_createShape()_. The method is a [wrapper](https://en.wikipedia.org/wiki/Wrapper_function) that calls the appropriate methods for the Base Shape. The square and the rectangle have relatively straightforward methods: both create a [QGraphicsRectItem](https://doc.qt.io/qt-5/qgraphicsrectitem.html) object; the square uses the same value for its width and height, while the rectangle uses the [multiplier variable](#The-area-angle-and-other-randomly-chosen-variables) for determining the height and width. The rhombus, on the other side, creates a [QGraphicsPolygonItem](https://doc.qt.io/qt-5/qgraphicspolygonitem.html) object in the following way: it creates a [QPolygonF](https://doc.qt.io/qt-5/qpolygonf.html) object to which it assigns, in the order given by the [relevant encoding](#The-encoding-of-the-Base-Shape), all 4 points of the shape and sets the polygon of the graphics item(the [QGraphicsPolygonItem](https://doc.qt.io/qt-5/qgraphicspolygonitem.html)) as the newly created polygon.  
The length of the sides, in all three cases, is determined by some simple geometry. The only one that may seem more complex is the rhombus, however, it should take only a pen, paper and a few minutes to understand the trigonometry behind the calculations.  

## 6. Creating the semi-circles
The most complex part of the internal logic is, by far, the part of it that handles the creation process for the semi-circles. The method that does this is _\_prepCircles()_, which is a sort of bigger wrapper for a bunch of different methods. In order to more clearly explain this method, I shall divide this section in multiple subsections.  
### 6a. The recursive call
As it is evident by the break condition at the beginning of the method code and by the recursive call at the end of it, this is a recursive method. This ensures that, in the case that two pairs(or, who knows, maybe even more in the future) of semi-circles need to be drawn, instead of bloating the init function with a loop or some if conditionals, everything is handled by the method itself. The break condition is, obviously, the case in which the numbers of semi-circle pairs that have been drawn so far(which is stored in the _soFar_ parameter) becomes equal to the number of semi-circle pairs that need to be drawn(stored in _self.\_circleNum_).
### 6b. Choosing the coordinates for the semi-circles
The first part of the drawing process is choosing the coordinates for the semi-circles. In order to understand how the coordinates are chosen, a basic knowledge of the [Qt coordinate system](https://doc.qt.io/qt-5/coordsys.html) and the way graphic items work is more than welcome.  
The code of the method relevant to this subsection is this:
```python
self._chooseSide() # chooses a side
checkForBreak = self._circNum
coords = self._chooseCoords(self._sidesWithCircles[sideLen]) # chooses the coords; the rhomb will return some coords ON the rhomb, not the coords of the top-left point
if checkForBreak != self._circNum: # if circNum is changed, that means there was no space for a circle of minimum radius of 60
    return 
```
Let's break down the code for further clarity.  
The first thing the program does is choosing on which side to draw the [outer semicircle](#3-The-encoding-of-the-Base-Shape-and-semi-circles). The algorithm is fairly straightforward, it randomly chooses a side of the Base Shape and it checks whether or not there is already a semi-circle drawn on it, until it finds an empty side. The implication of this is that _there can be only one semi-circle drawn(outer or inner) on any side at any given time_. This is done for simplicity, mainly.  
The next part of the code might look a bit puzzling. The _\_chooseCoords()_ method tries to find some coordinates on the chosen side from which it could draw a semi-circle of a radius of 60 pixels. I've chosen 60, because smaller values made really small circles that were barely noticeable. Obviously, the difficulty in choosing these coordinates comes from the inner circle, because a radius of 60 could make the newly drawn circle intersect another inner circle that has already been drawn. The problem is that this would mean _a certain area_(the intersection area of the 2 inner circles) _would be "cut off" from the Base Shape two times_, without being re-added two times(due to the way the algorithm works). Therefore, if a circle of a minimum radius of 60 cannot be drawn, the _\_prepCircles()_ method should stop. The break condition is handled by the **checkForBreak** variable, which is equal to the _\_circNum_ value before the execution of the _\_chooseCoords()_ method. If, after the execution, the values do not match, it means that there could be found no space for an appropriate inner semi-circle, and the function is stopped.  
One last thing that should be said, before moving to the next subsection, is what the coordinates actually mean. If the Base Shape is a square or a rectangle, the coordinates signify the top-left point of the [QGraphicsEllipseItems](https://doc.qt.io/qt-5/qgraphicsellipseitem.html). In the case of the rhombus, however, the coordinates signify the center of the semi-circles. This change of significance is due to the way methods for the rhombus work, which made having separate lists for the center and the top-left corner very useful. The reason the _coords_ list has four elements is because the last two elements are the coordinates of the inner semi-circle, while the first two are the coordinates of the outer semi-circle. The two semi-circles are drawn on opposite sides, in order to maintain simplicity(ie if the outer semi-circle is drawn on side 1, the inner one is drawn on side 3 etc).
 
### 6c. Choosing a value for the radius
After some coordinates were found, assuming they could be found, the program goes on to search for a value it could assign to the radius. Obviously, it could make a radius of at least 60 pixels, but bigger circles make for nicer shapes, so it will search for the biggest possible radius it can draw, using the given coordinates. The code for this is:
```python
radius = self._chooseRadius(self._sidesWithCircles[sideLen], coords[0], coords[1], coords[2], coords[3], coords)
newCoords = [coords[0], coords[1], coords[2], coords[3]] # given that lists are mutable, writing newCoords = coords would make any change to coords or newCoords apply to both lists, which is the opposite of what should happen here
self._resetCoords(None, None, None, None, self._sidesWithCircles[sideLen], radius, coords, newCoords)
```
The first line of the code should be pretty straightforward to understand. The _\_chooseRadius()_ method returns the biggest possible radius for an inner semi-circle drawn from the given coordinates(because an outer semi-circle could stretch up to the edges of the Base Shape, while an inner semi-circle might intersect with other inner semi-circles).   
The **newCoords** variable might seem fairly useless, and with good reason. However, as I explained earlier, if the Base Shape is a rhombus, the program keeps the coordinates of the center of the semi-circle in the _coords_ list, instead of the top-left corner of the graphics item. In order to store the top-left coordinates of the semi-circle for the rhombus, this **newCoords** variable will be used. In the case of a square or rectangle, it will be completely identical to the _coords_ list. The reason the assignment doesn't look like this:
```python
newCoords = coords
```
is because lists are mutable in python, and any change to, for example, the first element would affect both variables(names), which is the opposite of what should happen.  
The last line of code in this subsection "resets" the coordinates for the inner and outer semi-circles, using the value of the radius. The image below should explain pretty clearly why such a change in the coordinates would be needed:![resetCoords](https://user-images.githubusercontent.com/38582034/64921741-87ea6b80-d7cf-11e9-9a3b-b7465ab79a37.png)  
As it can be seen, in order to maintain its position on a given side, at least one of the XY coordinates has to change(in this case, since the "left" coordinate stays the same, it would be the Y coordinate that changes).  

### 6d. Finally creating the semi-circles
The code that manages the actual creation process of the two semi-circles is the following:
```python
circle, opCircle = self._makeCircle(self._sidesWithCircles[sideLen], newCoords[0], newCoords[1], newCoords[2], newCoords[3], radius)
self._circles.append(circle) 
self._circles.append(opCircle)
```
The two objects created, _**circle**_ and _**opCircle**_, short for opposite circle, are the outer and inner semi-circles, in this order.  
The object variable _\_circles_ is a list that contains all the semi-circles added to the Cell object.  

### 7. Creating and drawing the Final Item
The term "Final Shape" will be used to refer to the polygon made by adding and subtracting the outer and inner semi-circles from the Base Shape. The term "Final Item" is the [QGraphicsPolygonItem](https://doc.qt.io/qt-5/qgraphicspolygonitem.html) that contains the Final Shape.  
The creation process is fairly easy to understand. The method _\_createPolyItem()_ is a small method that simply creates the Final Item:
```python
def _createPolyItem(self):
    polyItem = QtWidgets.QGraphicsPolygonItem()
    polyItem.setPolygon(self._createPoly())
    return polyItem
```
The real "heavy lifting" of the creation process is done by the _\_createPoly()_ method. As its name suggests, the function returns a polygon, more exactly a [QPolygonF](https://doc.qt.io/qt-5/qpolygonf.html) object, that is the Final Shape.  
Without getting into too much detail, the method works in the following manner:
1. The first point(top-left point for squares and rectangles or the one given by the [relevant encoding](#3-The-encoding-of-the-Base-Shape-and-semi-circles) for rhombuses) is added to the Final Shape.
2. The program then searches for a semi-circle on the corresponding side(a point's corresponding side will be the side with the same number as the point, as given by the [relevant encoding](#3-The-encoding-of-the-Base-Shape-and-semi-circles)) and, should it find one, adds the semi-circle to the polygon. The addition process is done by adding a total of 180 * 16 points, each point being at the distance of 1/16 of a degree from any of its neighbors. This is essentially mimicking the way Qt draws ellipses. The real challenge about this is knowing with which point of the semi-circle to start. As it is shown in the image below, the "direction" in which the Final Shape is drawn is a clockwise one: ![pointDir](https://user-images.githubusercontent.com/38582034/65038995-e6435580-d959-11e9-976a-770cc2927fca.png)  
However, semi-circles are drawn in a _counter clockwise_ manner, which means that the _first point_ of a semi circle, i.e. the point on the circle which creates with the x-axis an arc of _n_ degrees, where _n_ is the _startAngle_ of the semi-circle [QGraphicsEllipseItem](https://doc.qt.io/qt-5/qgraphicsellipseitem.html) object, could, in certain cases, be on the exact opposite end that we would want it to be. The next picture will contain such an example: ![dirExample](https://user-images.githubusercontent.com/38582034/65040384-f14bb500-d95c-11e9-83b0-fafb5439d977.png)  
As it can be seen, the outer semi-circle's starting point is on the opposite end of where it should be on the circle. Inner semi-circles, on the other hand, don't have such a problem, since, while their direction is in direct conflict with the creation direction of the side of their corresponding outer semi-circle, their direction is the same as the side on which they are drawn, because opposing sides have opposing drawing directions(this is true for both clockwise and counter clockwise ways of creating a polygon). Therefore, outer semi-circles will be added starting from their _last point_(and going "in reverse" up until their _first point_), while inner semi-circles will be added normally.
3. If possible, the next point of the Base Shape is added and step 2 is repeated for the corresponding side. Otherwise, it means that all points have been added and the polygon is completed and, therefore, is returned.

***

This should be a pretty clear explanation of how the internal logic of the class works. Obviously, this has all been a simplification of the code, but it should be enough to grasp _what the code does_. 