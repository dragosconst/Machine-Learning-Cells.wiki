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
* _chooseRadius(side, sidex, sidey, opsidex, opsidey)
* _resetCoords(sidex, sidey, opsidex, opsidey, side, radius, coords = None, newCoords = None)
* _checkCircleColl(radius, circle, opCircle)
* _chooseCoords(side)
* _chooseCoordsSquareOrRect(side, radius)
* _chooseRadiusSquareOrRect(side, sidex, sidey, opsidex, opsidey)
* _resetCoordsSquareOrRect(sidex, sidey, opsidex, opsidey, side, radius, coords = None, newCoords = None)
* _chooseCoordsRhomb(side, radius)
* _chooseRadiusRhomb(side, sidex, sidey, opsidex, opsidey)
* _resetCoordsRhomb(side, radius, coords, newCoords)
* _getRhombPoints()
* _getRhombLines()
* _smallestDistRhomb(point, side)
* _drawShape(scene, view)
* _drawRhomb(scene, view)
* _drawRect(scene, view)
* _drawSquare(scene, view)

***
Oh boy, these sure look like a lot of methods. And to think that I haven't listed all the class\object variables! Don't worry yet, though, because, before diving right into explaining every method individually, I will attempt to explain the logic behind the Cell class(right now, it's just the Graphics-related part).

# The internal logic of the Cell
By internal logic, I mean the way the class objects function by themselves, ie irrelevant of any external conditions. This refers to, mainly, the initial drawing of the cell.
### The initial position of the Cell
Right now, the top-left point of the cell is assumed to be (300, 300), for debugging purposes, but there will be added some sort of determining a suitable randomish position later on.
### The base shape of the Cell
The term "base shape", which will often be used later on in the wiki and in the code, refers to the initial shape from which the Cell is drawn, which could be a square, a rectangle or a rhombus. The method _chooseShape() handles this choice, by choosing a random whole number in the [1, 3] interval. The signification of each number is given by the BaseShape enum class: the Square has the value one, the Rectangle has the value 2 and the Rhombus has the value 3. This class is used mainly to avoid [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) in the code. 
