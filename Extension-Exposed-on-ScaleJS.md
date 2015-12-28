# Extension Exposed on ScaleJS
The following are registered in the sandbox under: 
sandbox.windowFactory.* 

* **Vector**
* **Position** - Alias of Vector
* **Size** - Alias of Vector
* **BaseWindow**
* **DockWindow**
* **monitorManager**
* **windowManager**
* **openFinManager**
* **getMainWindow**
* **onReady**
* **isGlobalReady**

## void onReady(callback)
Will call the `callback` when the extension is setup and ready for use.

## bool isGlobalReady()
Returns a boolean value on whether or not the extension has finished loading yet.