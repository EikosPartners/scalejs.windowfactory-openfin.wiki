# DockWindow
Same as [[BaseWindow]], but adds the ability for this window, and other `DockWindow` instances to dock to one another.  
Docking windows changes their drag behavior. When windows are docked, they act as one large window when being dragged and snapped to others.

## addEventListener(`eventName`, `eventListener`)
Registers a callback `eventListener` on the event `eventName` on this manager.  
Same as [[BaseWindow]]'s, with the addition of the following events:
* dock
* undock

## dock(`other`)
Adds `other` and its docked group to this window's docked group.

## undock()
Removes this window from the docked group. If this window acted as a connector between windows, and now caused the docked group to be disconnected, the group will then divide into smaller groups based on what windows are connected to one another.

## isDocked()
Returns whether or not the window is docked with another window (true) or is by itself (false).  
**Returns:** bool