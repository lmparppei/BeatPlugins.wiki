More elaborate panels and views can be created using HTML. 

There are two options: **HTML panel** and **HTML window**. The panel is a modal, which allows you to display a one-time HTML screen, with buttons for dismissing it. HTML window is a standalone window, which you can update while the user edits the document. Both come with a preloaded CSS, which you can append to taste. 

Examples below use HTML code created straight inside the plugin code, but you probably should use `Beat.assetAsString()` to fetch the HTML content from a plugin asset. See the existing plugins for simple examples.

**NOTE**: You **cannot** run Beat plugin code from inside the windows. They are separate instances from the app itself. When using a HTML window, you can use `Beat.call(evalString)` at any time to execute JavaScript code in the plugin, or use `htmlWindow.runJS(evalString)` to evaluate code inside the window instance. This is a constant ping-pong of asynchronous data, but we'll get to that.

## HTML Panel

```javascript

Beat.htmlPanel(htmlContent, width, height, callback(result), okButton = true/false)
```

You can run JavaScript code inside your HTML page, but can't call normal Beat plugin methods. However, there is an object called `Beat` available inside the HTML scope, which can be used to call the host document and to store data to be passed on after the panel is done.

Callback method is invoked when the user closes the panel. Callback method receives `result` object, which contains two keys, `data` and `inputData`. You can use both. `data` is custom data set in code, while `inputData` has HTML form input values.

Optionally, you can set `okButton` to true, to have *OK* and *Cancel* buttons instead of the default *Close*. Pressing *OK* submits data and runs callback, while Cancel just closes the panel.

Always call `Beat.end()` in the callback to terminate the plugin and wipe it from memory. You don't have to do this, if you know what you are doing.


### Fetching data from the panel

There are three ways to fetch data from a HTML panel:

1) Storing an object (***note**: only an object*) into `Beat.data` inside your HTML. It will be returned in the callback alongside other data.

2) Using HTML inputs. Just remember to add `rel='beat'` attribute. The received object will then contain  `inputData` object, which contains every input with their respective name and value (and `checked` value, too).

3) Calling `Beat.call("javaScriptString")` inside the HTML sends code to be evaluated by the main plugin. **Note** that the JS parameter needs to be a string, ie. `Beat.call("Beat.log('Hello world');")`. 

If you want to create your own submit button, use `sendBeatData()` method in your JavaScript. 

HTML code:  
````html
<script>
    Beat.data = { customData: "This will be sent to the callback." }
</script>
<!-- Optional -->
<button onclick='sendBeatData()'>Send Data</button>
````

Plugin code:  
````javascript
Beat.htmlPanel(html, 400, 400, function (htmlData) {
    // We will now receive any data set in the HTML panel
    Beat.alert("This is what we got:", JSON.stringify(htmlData))
})
````


### Bare-bones example

```javascript
let htmlContent = "<h1>Hello World</h1>\
                   <input type='text' rel='beat' name='textInput'>\
                   <script>Beat.data = { 'hello': 'world' }</script>"

Beat.htmlPanel(
    htmlContent,
    600, 300,
    function (result) {
        /*
        Callback receives:
        result = {
            data: { hello: 'world' },
            inputData: [
                { name: 'textInput', value: '' }
            ]
        }
        */
        Beat.log(JSON.stringify(result))
        Beat.end()
    },
    true   // setting this true shows OK/Cancel buttons instead of plain Close
)
```


## HTML Window

A standalone, floating window. Creating a window will make plugins reside in memory, so be sure to terminate it using `Beat.end()` in callback, if needed.

```js
let htmlWindow = Beat.htmlWindow(htmlContent, width, height, callback)
```

The biggest difference to `htmlPanel` is that you can transfer data in real time between plugin and its HTML window.

`htmlWindow.runJS("evaluatedJavaScript")` evaluates the given JavaScript string in the window. Inside the HTML window, you can use `Beat.call("evaluatedJavaScript")` to access Beat. Think of this as a client/server setup.

**Always** remember to terminate the plugin using `Beat.end()` in the callback if you don't want to leave it running in the background.


### Interacting with windows

`htmlWindow.title` — window title, can be changed at any time  
`htmlWindow.setHTML(htmlString)` — set window content  
`htmlWindow.setRawHTML(htmlString)` — set window content, overriding any Beat injections (**Warning**: You won't be able to call any Beat methods after this)  
`htmlWindow.close()` — close the window and run callback  
`htmlWindow.runJS(javascriptString)` — sends JavaScript to be evaluated in the window  

`htmlWindow.focus()` — make this window key window  
`htmlWindow.toggleFullScreen()` — toggle full screen mode  
`htmlWindow.isFullScreen()` — checks if the window is in full screen mode (returns `true`/`false`)   

`htmlWindow.resizable` — if the window can be resized by user, `true` by default  
`htmlWindow.setFrame(x, y, width, height)` — set window position and size  
`htmlWindow.getFrame()` — returns position and size for the window  
`htmlWindow.screenSize()` — returns size for the screen window has appeared on  
`htmlWindow.screenFrame()` — returns the full frame for the screen (`{ x: x, y: y, width: w, height: h }`)  
`htmlWindow.gangWithDocumentWindow()` — attach the window to its document window (makes the window move along with the document window)  
`htmlWindow.detachFromDocumentWindow()` — detach from document window  


### Communicating with host plugin/document

You can run any regular JavaScript inside HTML panel/window, but **NOT** your normal Beat plugin code.

Think of it as host/client situation: plugin is the host, HTML window is the client. Communication is handled using strings containing JavaScript code. HTML window provides couple of methods for this.

To send data into an open window, use `Beat.runJS(evalString)`. It evaluates a **string** containing JavaScript code inside the HTML page.

If you want to run plugin code from inside an HTML window, you similarly need to send it to the plugin for evaluation using `Beat.call()`. For example: `Beat.call("Beat.log('Hello')")`.

There are some quirks because of JavaScript scope and asynchronous communication. This is why you **can't** run plain functions through evaluation.

For example, this _**WILL NOT WORK**_:

HTML:  
```html
<!-- This won't work: -->
<script>Beat.call("hello()");</script>
```

Plugin:  
```javascript
function hello() {
    Beat.alert("Hello World")
}
```

**Instead**, To call a custom function from inside the HTML, you need to register a custom `Beat` object.

Plugin:  
```javascript
Beat.custom = {
    hello: function () {
        Beat.alert("Hello World!")
    }
}
```

HTML:  
```html
<!-- This WILL work: -->
<script>Beat.call("Beat.custom.hello()");</script>
```

Communicating with the window is a constant and convoluted ping-pong of evaluations and stringified data. Look through existing plugin code or drop by Beat Discord to ask for help.  

### Two-way communication

**NOTE: Only available in Beat 1.99.2+ and macOS 11.0+**

If you are targeting macOS 11+, you can use callbacks and promises to transfer data between your plugin and window.

Plugin
```js
Beat.custom = {
    hello: function () {
        return "Hello world"
    }
}
```
HTML window
```js
Beat.callback("Beat.custom.hello()", (result) => {
    // This will log "Hello world"
    Beat.log(result)
})
```
You can also use promises:
```js
let promise = Beat.callAndWait("Beat.custom.hello()")
promise.then(
    function (result) {
        // Success
        Beat.log(result)
    },
    function (error) {
        // Something went wrong
        Beat.log(error)
    }
)
```

## Examples

### HTML window example

This example displays current scene title in a floating HTML window, and logs success whenever that happens.

```javascript
Beat.openConsole()

let htmlContent = "<b>Current Scene</b>\
                   <p id='sceneTitle'>...</p>\
                   <script>\
                       function setTitle(string) {\
                       	   var element = document.getElementById('sceneTitle');\
                           element.innerHTML = string\
                           Beat.call('Beat.custom.success()')\
                       }\
                   </script>"

let htmlWindow = Beat.htmlWindow(htmlContent, 300, 80, function () {
    Beat.end()
})

const scenes = Beat.outline()

Beat.onSceneIndexUpdate(function (index) {
    let scene = scenes[index]
    let title = scene.string
    htmlWindow.runJS("setTitle('" + title + "')")
})

Beat.custom = {
    success: function() { 
                  Beat.log("Success!")
             }
}
```

### Asset files

HTML files can be saved as assets in your plugin container folder, and then stored into a string variable.

```javascript
let ui = Beat.assetAsString("ui.html")
Beat.htmlWindow(ui, 600, 500, function () { Beat.end(); })
```


### Saving & recalling window frame

You can store the window position, so that when the plugin is opened next time, it shows at the same position.

```javascript
htmlWindow = Beat.htmlWindow(html, 800, 600, function () {
    // Save current frame position to plugin user defaults
    let frame = htmlWindow.getFrame()
    Beat.setUserDefault("frame", frame)
    Beat.end()
})

// Fetch plugin position from user defaults AFTER it was already opened.
// If a position was saved, set window frame accordingly.
const frame = Beat.getUserDefault("frame")
if (frame) htmlWindow.setFrame(frame.x, frame.y, frame.width, frame.height);
``` 
