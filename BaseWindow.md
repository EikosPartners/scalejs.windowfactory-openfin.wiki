# BaseWindow
The base window wrapper around OpenFin's window API.  
A prototype of the type `Window` (a wrapper of OpenFin's window objects).

## new BaseWindow(`config` or `OpenFin.Window`)
Takes an object `config` and creates a new OpenFin window, or takes a currently existing OpenFin window and returns a wrapper.  
**Returns:** Instance of BaseWindow

## BaseWindow(`config` or `OpenFin.Window`)
Alias of `new BaseWindow()`.

## toBase()
Used internally to resolve any extended prototype of BaseWindow down to a BaseWindow instance.  
**Returns:** Self

## getContentWindow()
**Returns:** content window of the BaseWindow's DOM.

## getDocument()
**Returns:** window.document of the BaseWindow's DOM.

## getBody()
**Returns:** window.document.body of the BaseWindow's DOM.

## getParent()
**Returns:** parent window of the current BaseWindow instance.

## getChildren()
**Returns:** an array of the current window's children.

## isChildOf(`otherWindow`)
Checks whether or not the current window is a child of `otherWindow`.  
**Arguments**  
* `otherWindow` - An instance of the type `Window`, e.g. BaseWindow.  
**Returns:** `bool`

## getPosition()
**Returns:** current Position (Vector) instance of the window's position.

## getVector()
Alias of `BaseWindow.getPosition()`.

## getWidth()
**Returns:** width of the window.

## getHeight()
**Returns:** height of the window.

## getSize()
**Returns:** current Size (Vector) instance of the window's size.

## getCollisionMeshWindows()
**Returns:** array of `Window` instances that add to this window's CollisionMesh.

## getCollisionMesh()
**Returns:** current `CollisionMesh` of this window.

## getBounds()
**Returns:** current `BoundingBox` of ONLY this window.

## getBoundingBox()
**Returns:** current `BoundingBox` of all `Window` instances in this window's `CollisionMesh`.

## getMonitor()
**Returns:** current `Monitor` this window is on, else `undefined`.

## addEventListener(`eventName`, `eventListener`)
Registers an event listener on this instance.  
Events include:  
* closed
* hidden
* shown
* minimized
* restored
* maximized
* focused
* resized
* moved
* blurred
* ready
* zoom
* childremove
* childadd
* parentset

## on(`eventName`, `eventListener`)
Alias of `addEventListener()`.

## once(`eventName`, `eventListener`)
Registers an event listener on this instance, and executes it ONLY once. Automatically removes listener after first trigger.  
**Note:** Uses `on()` and `off()` internally. Sets up its own wrapper listener function around `eventListener`. Currently impossible to remove `eventListener` before it is fired the first time.

## removeEventListener(`eventName`, `eventListener`)
Removes the event listener from the event.

## off(`eventName`, `eventListener`)
Alias of `removeEventListener()`.

## clearEvent(`eventName`)
Removes ALL event listeners listening on the event.

## triggerEvent(`eventName` [, `arg0` [, `arg1` [...]]])
Calls all event listeners on `eventName` and passes the arguments to them.

## isReady()
Returns whether window is setup and DOM is ready.  
**Returns:** `bool`

## isVisible()
Returns whether window is visible (true) or hidden (false).  
**Returns:** `bool`

## isHidden()
Returns whether window is hidden (true) or visible (false).  
**Returns:** `bool`

## isFocused()
Returns whether window has focus (true) or blurred (false).  
**Returns:** `bool`

## isChildFocused()
Returns whether a child of the window has focus (true) or blurred (false).  
**Returns:** `bool`

## isBlurred()
Returns whether a child of the window is blurred (true) or has focus (false).  
**Returns:** `bool`

## isMinimized()
Returns whether window is minimized (true) or not (false).  
**Returns:** `bool`

## isRestored()
Returns whether window is restored (true) [aka not minimized, maximized, or hidden] or not (false).  
**Returns:** `bool`

## isMaximized()
Returns whether window is maximimized (true) or not (false).  
**Returns:** `bool`

## isClosed()
Returns whether window has been closed (true) or is still open (false).  
**Returns:** `bool`

## onReady(`callback`)
Calls `callback` when window is setup (events and such) and DOM is ready.

## onDOMReady(`callback`)
Calls `callback` when window's DOM is ready.

## getGUID()
**Returns:** `String` representing the unique identifier for the window.

## getUUID()
Alias of `getGUID()`.

## getTitle()
**Returns:** window's taskbar title.

## setTitle(title)
Sets the window's taskbar title.

## getZoom()
**Returns:** `Number` representing % zoom (where 1.0 is 100%).

## setZoom(`zoom`)
Sets the current window's zoom level.

## resetZoom(`zoom`)
Resets the current window's zoom level to 100%.

## zoomIn()
Simulates zooming in with the mouse wheel.

## zoomOut()
Simulates zooming out with the mouse wheel.

## fitToElement([`element`])
Fits the window's size to the element's size. Element must be found in the current window.  
If `element` is omitted, it will default to what was set in the `config` object.  
**Arguments:**  
* `element` [Optional] -  either a query selector string, or DOM element.

## addDraggableElements(`elements`)
Adds the elements in `elements` to the list of elements which can drag the window.  
Example usage: Title bar.  
**Arguments:**  
* `elements` - a query selector or array of elements

## addDefaultDraggableElements()
Same behavior as:  
`addDraggableElements('.ui-draggable')`

## moveTo(left, top, callback, errorCallback)
Moves window and it's group to `new Position(left, top)`.  
Calls `callback` when finished moving.  
Calls `errorCallback` if there was an error moving the window.

## close(...)
Is a wrapper around the OpenFin function.
**Note:** If `config.hideOnClose` is `true`, the call is equivalent to `.hide()`.

## _close(...)
Is a wrapper around the OpenFin function `.close()`. Ignores `config.hideOnClose`.

## minimize(...)
Is a wrapper around the OpenFin function.  
**Note:** If `config.showTaskbarIcon` is `false`, and `config.hideOnClose` is `true` the call is equivalent to `.hide()`.  
**Note:** If `config.showTaskbarIcon` is `false`, and `config.hideOnClose` is `false` the call is equivalent to `.close()`.

## maximize(...)
Is a wrapper around the OpenFin function.

## show(...)
Is a wrapper around the OpenFin function.

## showAt(...)
Is a wrapper around the OpenFin function.

## restore(...)
Is a wrapper around the OpenFin function.

## resizeTo(...)
Is a wrapper around the OpenFin function.

## setBounds(...)
Is a wrapper around the OpenFin function.

## hide(...)
Is a wrapper around the OpenFin function.

## bringToFront(...)
Will bring this window, and it's children, to the front.  
Is a wrapper around the OpenFin function.

## focus(...)
Is a wrapper around the OpenFin function.

## animate(...)
Is a wrapper around the OpenFin function.

## updateOptions(...)
Is a wrapper around the OpenFin function.

## setParent(`parent`)
Sets the parent of this window to `parent`.  
This function will automatically remove this window from it's previous parent's child list.

## addChild(`child`)
Adds the `child` window to this window's child list.  
It executes the following code: `child.setParent(this)`