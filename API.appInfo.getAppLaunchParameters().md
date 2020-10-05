> Arguments: no arguments\
> Returns: `String` - the launch parameters your app was opened with

`API.appInfo.getAppLaunchParameters()` returns the launch parameters your app was opened with. Launch parameters are like arguments passed to your app that specify certain actions your app should take or content your app should show upon launching. You choose what to do with launch parameters, and how they work with your app.

**Note:** If your app uses launch parameters, make sure you also set [[API.appInfo.eventHandlers.appLaunchParametersUpdate()]], so that your app accepts launch parameters even when it's already open.

### Example use:
    API.init("myApp").then(() => {
            
            var launchParameters = API.appInfo.getAppLaunchParamters();
            if (launchParameters) showThisContent(launchParameters);
            
            API.appLifecycle.appContentReady("My Lovely App");
    
    });

### Related:
- [[API.appInfo.eventHandlers.appLaunchParametersUpdate()]]