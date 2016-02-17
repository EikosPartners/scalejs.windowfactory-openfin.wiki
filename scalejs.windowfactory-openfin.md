# scalejs-windowfactory-openfin
This is the script that registers this extension onto scalejs.

## new scalejs.windowfactory.Vector(`Vector` or `left, top`)
See [[Vector]]...

## new scalejs.windowfactory.Position(`Position` or `left, top`)
See [[Position|Vector]]...

## new scalejs.windowfactory.Size(`Size` or `left, top`)
See [[Size|Vector]]...

## new scalejs.windowfactory.BoundingBox(`BoundingBox` or `left, top, right, bottom`)
See [[BoundingBox]]...

## new scalejs.windowfactory.CollisionMesh(`CollisionMesh` or `boxes`)
See [[CollisionMesh]]...

## new scalejs.windowfactory.BaseWindow(`config` or `OpenFin.Window`)
See [[BaseWindow]]...

## new scalejs.windowfactory.DockWindow(`config` or `OpenFin.Window`)
See [[DockWindow]]...

## scalejs.windowfactory.monitorManager
See [[monitorManager]]...

## scalejs.windowfactory.windowManager
See [[windowManager]]...

## scalejs.windowfactory.openFinManager
See [[openFinManager]]...

## scalejs.windowfactory.getMainWindow()
Returns the application's main window. This window is setup in OpenFin's app.json config file.  
**Return:** Instance of the type `Window`, e.g. [[BaseWindow]].

## scalejs.windowfactory.isReady()
Returns whether or not this extension is ready for function calls.  
**Note:** Internally this extension must wait for all managers to finish loading and setting up before it can safely execute functions.  
**Returns:** `bool`

## scalejs.windowfactory.onReady(`callback`)
Calls the `callback` when manager is ready.