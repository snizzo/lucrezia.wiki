`Movable` class is used as an abstract class to define classes that implements movement by user input of any type.

Including:<br>
`from grid.Movable import Movable`

Usage:<br>
`setMovableNode(node)` allows either a `NodePath` or a `GameEntity` to be set as an argument. In case of a GameEntity, a valid `node.getNode()` returning `NodePath` should be set. Potentially, any object containing a valid `NodePath` could be handled.