`Movable` class is used as an abstract class to define classes that implements movement by user input of any type.

Including:<br>
`from grid.Movable import Movable`

Usage:<br>
Create a class that inherits from Movable and specify:
 - `setMovable(value, speed=0.1)`: accepts / ignores move events
 - `def stopMoveUp(self)`: triggers when movement up is stopped (eg. an `arrow_up-up` event)
 - `def stopMoveDown(self)`:
 - `def stopMoveLeft(self)`:
 - `def stopMoveRight(self)`:
 - `def startMoveUp(self)`: triggers when movement up began (eg. an `arrow_up` event)
 - `def startMoveDown(self)`:
 - `def startMoveLeft(self)`:
 - `def startMoveRight(self)`: