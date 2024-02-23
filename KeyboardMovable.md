`KeyboardMovable` is used to move nodes using a keyboard with arrows.

Usage:
Set the node you want to move to inherit also from `KeyboardMovable` and then set:

 - `setMovableNode(node, speed = 0.1)` allows either a `NodePath` or a `GameEntity` to be set as an argument. In case of a GameEntity, a valid 
 - `node.getNode()` returning `NodePath` should be set. Potentially, any object containing a valid `NodePath` could be handled.

The node will responds to keyboard movements once in game. `KeyboardMovable` is mainly used in debugging scenarios.