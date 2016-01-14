In this example, we create a popup window. This popup window is not dockable, and can't be resized. It also is not shown until we add our logic to it.

```javascript
define([
    'sandbox!popup'
], function (
    sandbox
) {
    "use strict";
    var BaseWindow = sandbox.windowfactory.BaseWindow,
        windowManager = sandbox.windowfactory.windowManager;

    // Create our main window:
    var popupWindow = new BaseWindow({
        "defaultWidth": 400,
        "defaultHeight": 600,
        "resizable": false,
        "autoShow": false,
        "url": 'popup.html'
    });

    // Add function to setup HTML and logic before rendering the window:
    popupWindow.onReady(function () {
        // ...setup HTML, and add logic...
        this.show();
    });

    // Add a 'closed' event listener:
    popupWindow.addEventListener("closed", function () {
        console.debug("Popup window was closed!");
    });

    return popupWindow;
});
```