# CollisionMesh
Contains an array of [[BoundingBox]]es. This is used to represent a group of windows as one interactive object.
It contains the following properties:
* `boxes` - [[BoundingBox]] array

## new CollisionMesh(`boxes` or `box`)
**Note:** Each `box` must have the method `getBoundingBox`, or be an instance of [[CollisionMesh]].  
Used to create a new [[CollisionMesh]] instance (or a copy of another [[CollisionMesh]]).  
**Returns:** [[CollisionMesh]]

## CollisionMesh(`boxes` or `box`)
Alias of `new CollisionMesh()`.

## clone()
Returns a clone of the current instance.  
**Returns:** [[CollisionMesh]]

## getWidth()
Returns the width of the mesh.  
**Returns:** `Number`

## getHeight()
Returns the height of the mesh.  
**Returns:** `Number`

## getSize()
Returns the size of the mesh.  
**Returns:** [[Size|Vector]]

## getPosition()
Returns the top-left position of this collision mesh.  
**Returns:** [[Position|Vector]]

## getBoundingBox()
Returns the bounding box around all of the `boxes`.
**Returns:** [[BoundingBox]]

## getCollisionMesh()
Returns the current instance to pipe more functions.  
**Returns:** **self**

## moveTo(`Position` or `left, top`)
Moves this to the given position.  
**Returns:** **self**

## moveBy(`Vector` or `left, top`)
Moves this by a given amount.  
**Returns:** **self**

## isContains(`other`)
Checks to see if `other` is encapsulated by this collision mesh.  
**Returns:** `bool`

## isTouching(`other`)
Checks to see if the edges of `other` are touching one of the `boxes` edges.  
**Returns:** `bool`

## someTouching(`others`)
**Note:** `others` can be an array, or a single instance  
Checks to see if one of the edges of `others` are touching one of the `boxes` edges.  
**Returns:** `bool`

## isColliding(`other`)
Checks to see if part of `other` collides with the collision mesh.  
**Returns:** `bool`

## someColliding(`others`)
Checks to see if part of at least one of `others` collides with the collision mesh.  
**Returns:** `bool`

## getColliding(`other`)
**Note:** `other` must be an object who has the `getCollisionMesh` method, can be passed to `CollisionMesh()`.  
Resolves `other` into a [[CollisionMesh]] with `boxes`.  
Returns the first one of `boxes` collides with this collision mesh.  
Returns `undefined` if nothing collides.  
**Returns:** One of `boxes` or `undefined`
