# openFinManager
Manages the OpenFin configuration and startup sequence.

## version
A variable containing a `String` of the OpenFin version.

## majorVersion
A variable containing a `Number` of the OpenFin's major version.

## isready()
Returns whether or not OpenFin is setup and ready for function calls.  
**Returns:** `bool`

## onReady(`callback`)
Calls the `callback` when manager is ready.