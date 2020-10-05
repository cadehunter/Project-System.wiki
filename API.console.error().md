> Arguments: `message`:`String` - the error message you wish to log to the console\
> Returns: no return

`API.console.error()` logs errors in System's JavaScript console, not the JavaScript console of your app's `iframe`. This functionality is similar to the native `throw` statement in JavaScript.

### Example use:
    
    try {
        runSomeCode();
    } catch(error) {
        API.console.error(error.message);
    }

### Related:
- [[API.console.log()]]