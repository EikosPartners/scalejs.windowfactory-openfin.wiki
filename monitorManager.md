# monitorManager
Manages the monitor instances created by the extension.

## new Monitor(`monitorObject`)
See [[Monitor]]...

## getMonitors()
Returns an array of all of the monitors registered in the manager.  
**NOTE:** This function creates a copy of the internal monitor array, but not the monitors themselves, allowing for safe modification of the array.  
**Returns:** Array of [[Monitor]] instances.

## getPrimaryMonitor()
Returns the current primary monitor of the computer.  
**Returns:** [[Monitor]] instance

## determineMonitor(`position` or `left, top`)
If `left` and `top` are passed, they will be converted internally to `position`, which is a [[Position|Geometry#vector]] instance.  
Returns the monitor which contains the `position`.  
**Returns:** [[Monitor]] instance or `undefined`

## getDeviceScaleFactor()
Returns the computer's main UI scale factor.  
**Returns:** `Number` representing the % scale factor (a value of 1 means 100%)

## getDeviceScaleInvFactor()
Returns 1/getDeviceScaleFactor().  
**Note:** This is used inside of the extension to speed up the drag calculations (since it gets rid of the FPU operations).  
**Returns:** `Number`

## getMouseMonitor()
Returns the monitor which the mouse cursor currently is located in.  
**Returns:** [[Monitor]] instance

## isVisible(`window` or `collisionMesh` or `boundingBox` or `position`)
Checks to see if the given object is at least partially visible on any monitor.  
**Returns:** `bool`

## isReady()
Returns whether or not this manager is ready for function calls.  
**Note:** Internally this manager must wait for OpenFin to finish loading and starting up before it can retrieve the monitors.  
**Returns:** `bool`

## onReady(`callback`)
Calls the `callback` when manager is ready.