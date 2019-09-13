# The Cell class

The Cell class is supposed to be a class that encompasses all the relevant info of a cell and also handles the cell's drawing, collision etc. In other words, it contains both the Graphics-related part of a cell and the Information-related part. At the moment(13.09.2019), it only contains data relevant for the Graphics part, since the work on the A.I. has not even started yet.

***
## The functions of the Cell class so far are:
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