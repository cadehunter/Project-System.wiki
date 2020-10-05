> Arguments: `appID`:`String` - your app's appID\
> Returns: `Promise` representing completion of API setup tasks

`API.init()` is the function every System app uses to prepare the API for use. It is an essential function and should be used before calling any other API methods. You should typically call this method in the first line of your app's script.

You may wish to perform the actions of this method manually in your code instead of calling the method, but this is not recommended. If the functionality of this method changes, your app may break or not function properly.

### Example use:
Typically, your use of this method should follow one of two formats:

Either call `.then()` on the returned `Promise` immediately, and perform your UI setup code in the `resolve()` function, as follows...

    API.init("myApp").then(() => {
    
        prepareMyAppUI();
        API.appLifecycle.appContentReady("My Lovely App");
    
    });

... or save the returned `Promise` to a variable and call `.then()` on it after you've completed your UI setup code:

    var returnedPromise = API.init("myApp");
    
    prepareMyAppUI();
    
    returnedPromise.then(() => {
        API.appLifecycle.appContentReady("My Lovely App");
    });

Due to the nature of promises and the `.then()` method, this setup also works.

### Related:
- [[API.appLifecycle.appContentReady()]]