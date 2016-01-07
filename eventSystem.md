# eventSystem
Manages the global events on this extension.  
**Note:** This part of the extension is not fully utilized. Some events only appear prototypes, and not this.

## addEventListener(`eventName`, `eventListener`)
Registers a callback `eventListener` on the event `eventName` on this manager.  
Events include:
* `monitors` - when the monitorManager receives changes to the monitors.

## removeEventListener(`eventName`, `eventListener`)
Removes the callback `eventListener` from the event `eventName`.

## triggerEvent(`eventName` [, `arg0` [, `arg1` [...]]])
Calls all event listeners on `eventName` and passes the arguments to them.