> App-assignable method called when your app receives new launch parameters

If your app's launch parameters are updated after your app launches (for instance, if the user attempts to open your app with different launch parameters while your app is already open), the API will automatically call `API.appInfo.eventHandlers.appLaunchParametersUpdate()`.

If your app supports launch parameters, you should assign a launch parameter handling function to this property. You should typically assign this function in your resolution handler for `[[API.init()]]`.

In your handler function, handle the parameter change the same way as you do the initial launch parameters, so that your app's behavior is consistent for the user.

### Example use:
    API.init("myApp").then(() => {
            
            var launchParameters = API.appInfo.getAppLaunchParameters();
            if (launchParameters) showThisContent(launchParameters);
            
            API.appInfo.eventHandlers.appLaunchParametersUpdate = function () {
                showThisContent(API.appInfo.getAppLaunchParameters());
            }
            
            API.appLifecycle.appContentReady("My Lovely App");
    
    });

### Related:
- [[API.appInfo.getAppLaunchParameters()]]