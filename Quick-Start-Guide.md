# Want to develop an app for System? You're in the right place!
System apps are web apps that utilize the System API and some special organization patterns. That means you can use all of the power of HTML, CSS, and Javascript in your System app, but you also get special functionality and integration with System through the System API. Let's get started!

***

To start, lets make a folder called `my-system-app` (don't worry, we'll change the name later). We'll create a few files inside as well:\
- index.html\
- index.js\
- index.css\
- manifest.json

Great! Now let's get started on your app.

Let’s fill in the index.html file with some starter code:

    <!DOCTYPE HTML>
    <html>
        
        <head>
            
            <link rel="stylesheet" type="text/css" href="index.css">
            <link rel="stylesheet" type="text/css" href="../../css/appDefaultStyles.css">
            
        </head>
        
        <body>
            <p>Hello World!</p>
            
            <script src="../../api.js"></script>
            <script src="index.js"></script>
            
        </body>
        
    </html>

And we’ll also fill in our index.is file:


    API.init("myApp")
        .then(() => {
        
            API.appLifecycle.appContentReady("testApp");
        
        });



Believe it or not, we now have a working System app!

***

**Here’s how it works:** when System opens our app, our `index.html` file is parsed. When our `index.js` code is run, we first call `API.init()` and we pass in our `appID`.

(An `appID` is what System uses to identify apps. When you submit your app to the System Shop, you’ll get an official `appID`, but until then, we’ll use this `”myApp”` ID.)

`API.init()` returns a `Promise`, so we can call `.then()` on it to listen for the resolution of the `Promise`. When it resolves, we call `API.appLifecycle.appContentReady()`. This function tells System that our app has loaded its UI and is ready to be displayed to the user. (If you have to run any code to prepare your app’s content for use, put it before this line.) The argument we pass to `appContentReady()` is the `String` we want to display in our app’s window title bar.

**That’s it!** You’ve started your first System app!