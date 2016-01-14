# Monitor
The base monitor wrapper around OpenFin's monitor API.
A prototype of the type Monitor (a wrapper of OpenFin's monitor objects).

## deviceId
Same as OpenFin monitor's deviceId.

## name
Same as OpenFin monitor's name.

## deviceScaleFactor
Same as OpenFin monitor's deviceScaleFactor.

## deviceScaleInvFactor
Same as `1 / this.deviceScaleFactory`.

## displayDeviceActive
Same as OpenFin monitor's displayDeviceActive.

## monitorRect
Same as OpenFin monitor's monitorRect.

## availableRect
Same as OpenFin monitor's availableRect.

## getPosition()
Returns a [[Position|Geometry#vector]] instance of `this.monitorRect`.  
**Returns:** [[Position|Geometry#vector]] instance

## getBounds()
Returns a [[BoundingBox|Geometry#boundingbox]] instance of `this.monitorRect`.  
**Returns:** [[BoundingBox|Geometry#boundingbox]] instance

## getBoundingBox()
Alias of `this.getBoundingBox`.

## getCollisionMesh()
Returns a [[CollisionMesh|Geometry#collisionmesh]] instance of `this.getBoundingBox()`.  
**Returns:** [[CollisionMesh|Geometry#collisionmesh]] instance

## isContains(`other`)
Checks to see if `other` is encapsulated by `this.getBoundingBox()`.  
**Returns:** bool

## isTouching(`other`)
Checks to see if the edges of `other` are touching the monitor's edges.  
**Returns:** bool

## someTouching(`others`)
**Note:** `others` can be an array, or a single instance  
Checks to see if one of the edges of `others` are touching the monitor's edges.  
**Returns:** bool

## isColliding(`other`)
Checks to see if part of `other` collides with the monitor.  
**Returns:** bool

## someColliding(`other`)
Checks to see if part of at least one of `others` collides with the monitor.  
**Returns:** bool