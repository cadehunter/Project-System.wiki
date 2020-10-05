> App-assignable method called when System is preparing to close your app

When System is preparing to close your app, the `API.appInfo.eventHandlers.appPrepareToCloseHandler()` function is called. By default, this function immediately calls `API.appLifecycle.appReadyToClose()`, and no further action is needed on part of the app.

However, if your app needs to save its progress or perform another action before it is terminated, you can assign a different function to `API.appInfo.eventHandlers.appPrepareToCloseHandler`. In this function, you may perform whatever action is required in order to prepare your app for termination. However, you must call `API.appLifecycle.appReadyToClose()` within the function after performing these actions, in order to alert System that your app is ready to be terminated.

### Example use:
    API.appInfo.eventHandlers.appPrepareToCloseHandler = function () {
    
        saveProgress();
        API.appLifecycle.appReadyToClose();
    
    }

### Related:
- [[API.appLifecycle.appReadyToClose()]]