> Arguments: `message`:`String` - the message you wish to log to the console\
> Returns: no return

`API.console.log()` logs messages in System's JavaScript console, not the JavaScript console of your app's `iframe`. This functionality is useful when debugging parts of your app while it's running in System.

### Example use:
    function myFunction(a, b, c) {
        
        var result = a + b;
        result *= 2;
        
        API.console.log("Function resulted in: " + result);
        
        return result;
        
    }

### Related:
- [[API.console.error()]]