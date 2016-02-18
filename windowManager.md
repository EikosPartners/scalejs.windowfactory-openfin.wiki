# windowManager
Manages the non-closed window instances created by the extension.

## addEventListener(`eventName`, `eventListener`)
Registers a callback `eventListener` on the event `eventName` on this manager.  
Events include:
* register
* remove

## on(`eventName`, `eventListener`)
Alias of `addEventListener()`.

## once(`eventName`, `eventListener`)
Registers an event listener on this instance, and executes it ONLY once. Automatically removes listener after first trigger.  
**Note:** Uses `on()` and `off()` internally. Sets up its own wrapper listener function around `eventListener`. Currently impossible to remove `eventListener` before it is fired the first time.

## removeEventListener(`eventName`, `eventListener`)
Removes the callback `eventListener` from the event `eventName`.

## off(`eventName`, `eventListener`)
Alias of `removeEventListener()`.

## registerWindow(`window`)
**NOTE: FOR INTERNAL USE ONLY! DO NOT USE!**  
Registers a new `window` in the manager.

## registerApplicationWindow(`window`)
**NOTE: FOR INTERNAL USE ONLY! DO NOT USE!**  
Registers a new global/root `window` (it is considered to not be a child of any other window).

## removeWindow(`window`)
**NOTE: FOR INTERNAL USE ONLY! DO NOT USE!**  
Removes the `window` from the window list in the manager.

## removeApplicationWindow(`window`)
**NOTE: FOR INTERNAL USE ONLY! DO NOT USE!**  
Removes the `window` from the root window list.

## getWindow(`title`)
Finds and returns the window with the given `title`.  
**Returns:** Instance of the type `Window`, e.g. [[BaseWindow]].

## getWindows()
Returns an array of all of the windows registered in the manager.  
**NOTE:** This function creates a copy of the internal window array, but not the windows themselves, allowing for safe modification of the array.  
**Returns:** `Array` of `Window` instances, e.g. [[BaseWindow]].

## getApplicationWindows()
Returns an array of all of the root windows registered in the manager.  
**NOTE:** This function creates a copy of the internal root window array, but not the windows themselves, allowing for safe modification of the array.  
**Returns:** `Array` of `Window` instances, e.g. [[BaseWindow]].

## getWindowByElement(`element`)
Returns the window which contains the DOM `element`.  
**Returns:** Instance of the type `Window`, e.g. [[BaseWindow]].

## getWindowByName(`name`)
**NOTE:** _Deprecated_  
Finds and returns the window with the config `name`.  
**Returns:** Instance of the type `Window`, e.g. [[BaseWindow]].

## getUniqueWindowName()
Generates a unique window name that can be passed to the [[BaseWindow]] `config.name`.  
**Returns:** String

## getVisibleWindows()
Returns all windows currently visible on any monitor.  
**Returns:** `Array` of `Window` instances, e.g. [[BaseWindow]].