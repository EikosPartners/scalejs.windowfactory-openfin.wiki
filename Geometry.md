# Geometry
This extension uses an internal geometry library to make it easier to do bound checks and position calculations. Each geometry object is written as a prototype.

## Vector
Sometimes aliased as Position and Size.

### new Vector(`Vector` or `left, top`)
Used to create a new Vector instance (or a copy of another Vector).

### Vector Vector.clone()
Returns a clone of the current vector instance.

### Vector Vector.getVector()
Returns the current Vector instance to pipe more functions.  
Used internally to resolve any geometry down to a Vector.

### Vector Vector.getBoundingBox()
Returns a BoundingBox instance version of this Vector similar to:  
new BoundingBox(Vector.left, Vector.top, Vector.left, Vector.top)

### Vector Vector.set(Vector)
Returns the current Vector instance to pipe more functions.  
Sets the current Vector instance to the same position as the other Vector.  
This function will resolve the object passed as Vector, provided it has `getVector` as a method on the object.

### Vector Vector.add(Vector)
Returns the current Vector instance to pipe more functions.  
Adds the Vector passed's left and top to the current Vector instance's.  
This function will resolve the object passed as Vector, provided it has `getVector` as a method on the object.

### Vector Vector.subtract(Vector)
Returns the current Vector instance to pipe more functions.  
Subtracts the Vector passed's left and top to the current Vector instance's.  
This function will resolve the object passed as Vector, provided it has `getVector` as a method on the object.

### Vector Vector.moveTo(left, top)
Returns the current Vector instance to pipe more functions.  
Sets the current Vector instance's left and top.

## BoundingBox

## CollisionMesh
