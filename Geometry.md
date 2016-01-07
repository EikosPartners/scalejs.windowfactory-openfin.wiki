# Geometry
This extension uses an internal geometry library to make it easier to do bound checks and position calculations. Each geometry object is written as a prototype.

## Vector
Sometimes aliased as Position and Size.

### new Vector(`Vector` or `left, top`)
Used to create a new Vector instance (or a copy of another Vector).  
**Returns:** [[Vector|Geometry#vector]] instance

### Vector.clone()
Returns a clone of the current vector instance.  
**Returns:** [[Vector|Geometry#vector]] instance

### Vector.getVector()
Returns the current Vector instance to pipe more functions.  
**Returns:** [[Vector|Geometry#vector]] instance

### Vector.getBoundingBox()
Returns a BoundingBox instance version of this Vector similar to:  
new BoundingBox(Vector.left, Vector.top, Vector.left, Vector.top)  
**Returns:** [[BoundingBox|Geometry#boundingbox]] instance

### Vector.getCollisionMesh()
Returns a CollisionMesh instance version of this Vector similar to:  
new CollisionMesh(Vector.getBoundingBox())  
**Returns:** [[CollisionMesh|Geometry#collisionmesh]] instance

### Vector.set(`Vector`)
**Note:** This function will resolve the object passed as `Vector`, provided it has a `getVector` method on the object.  
Returns the current Vector instance to pipe more functions.  
Sets the current Vector instance to the same position as the other `Vector`.  
**Returns:** [[Vector|Geometry#vector]] instance

### Vector.add(`Vector`)
**Note:** This function will resolve the object passed as `Vector`, provided it has a `getVector` method on the object.  
Returns the current Vector instance to pipe more functions.  
Adds the `Vector` instance's left and top to the current Vector instance's.  
**Returns:** [[Vector|Geometry#vector]] instance

### Vector.subtract(`Vector`)
**Note:** This function will resolve the object passed as `Vector`, provided it has a `getVector` method on the object.  
Returns the current Vector instance to pipe more functions.  
Subtracts the `Vector` instance's left and top to the current Vector instance's.  
**Returns:** [[Vector|Geometry#vector]] instance

### Vector.moveTo([`left`], [`top`])
Returns the current Vector instance to pipe more functions.  
Sets the current Vector instance's left and top.  
**Returns:** [[Vector|Geometry#vector]] instance

## BoundingBox
Contains an axis-aligned bounding box, used for windows and monitors.

### new BoundingBox(`BoundingBox` or `left, top, right, bottom`)

## CollisionMesh
