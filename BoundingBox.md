# BoundingBox
Contains an axis-aligned bounding box, used for windows and monitors.
It contains the following properties:
* `left` - x-aligned
* `top` - y-aligned
* `right` - x-aligned
* `bottom` - y-aligned

## new BoundingBox(`BoundingBox` or `left, top, right, bottom`)
Used to create a new [[BoundingBox]] instance (or a copy of another [[BoundingBox]]).  
**Returns:** [[BoundingBox]] instance

## BoundingBox(`BoundingBox` or `left, top, right, bottom`)
Alias of `new BoundingBox()`.

## clone()
Returns a clone of the current instance.  
**Returns:** [[BoundingBox]] instance

## getWidth()
Returns the width of the bounding box.  
**Returns:** `Number`

## getHeight()
Returns the height of the bounding box.  
**Returns:** `Number`

## getSize()
Returns the size of the bounding box.  
**Returns:** [[Size|Vector]]

## getPosition()
Returns the top-left position of this bounding box.  
**Returns:** [[Position|Vector]]

## getBoundingBox()
Returns the current instance to pipe more functions.  
**Returns:** **self**

## getCollisionMesh()
Returns the collision mesh of this bounding box.  
**Returns:** [[CollisionMesh]]

## getCenterPosition()
Returns the center position of this bounding box.  
**Returns:** [[Position|Vector]]

## getCenteredOnPosition(`other`)
Returns the position to move this bounding box to, in order to center it on `other`.  
**Returns:** [[Position|Vector]]

## moveTo(`Position` or `left, top`)
Moves this to the given position.  
**Returns:** **self**

## moveBy(`Vector` or `left, top`)
Moves this by a given amount.  
**Returns:** **self**

## resizeTo(`Size` or `width, height`)
Resize the width and height of this to `Size`.  
**Returns:** **self**

## isContains(`other`)
Checks to see if `other` is encapsulated by this bounding box.  
**Returns:** `bool`

## someContains(`others`)
**Note:** `others` can be an array, or a single instance  
Checks to see if at least one of `others` is encapsulated by this bounding box.  
**Returns:** `bool`

## isTouching(`other`)
Checks to see if the edges of `other` are touching this box's edges.  
**Returns:** `bool`

## someTouching(`others`)
**Note:** `others` can be an array, or a single instance  
Checks to see if one of the edges of `others` are touching this box's edges.  
**Returns:** `bool`

## isColliding(`other`)
Checks to see if part of `other` collides with the bounding box.  
**Returns:** `bool`

## someColliding(`others`)
Checks to see if part of at least one of `others` collides with the bounding box.  
**Returns:** `bool`

## getColliding(`others`)
**Note:** `others` must be an array of objects who have the `getBoundingBox` method.  
Returns the first one of `others` collides with this bounding box.  
Returns `undefined` if nothing collides.  
**Returns:** One of `others` or `undefined`

## isTouchingEdge(`others`)
Same as `isTouching` except the edges are not finite, and instead are extended indefinitely.  
**Returns:** `bool`
