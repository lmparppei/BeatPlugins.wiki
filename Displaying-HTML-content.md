More elaborate panels and views can be created using HTML. 

There are two options: **HTML panel** and **HTML window**. The panel is a modal, which allows you to display a one-time HTML screen, with buttons for dismissing it. HTML window is a standalone window, which you can update while the user edits the document. Both come with a preloaded CSS, which you can append to taste. 

**NOTE**: You **cannot** run Beat plugin code from inside the windows. They are separate instances from the app itself. When using a HTML window, you can use `Beat.call(evalString)` at any time to execute JavaScript code in the plugin, or use `htmlWindow.call(evalString)` to evaluate code inside the window instance. This is a constant ping-pong of asynchronous data, but we'll get to that.

## HTML Panel

```javascript

Beat.htmlPanel(htmlContent, width, height, callback(result), okButton = true/false)
```

You can run JavaScript code inside your HTML page, but can't call normal Beat plugin methods. However, there is an object called `Beat` available inside the HTML scope, which can be used to call the host document and to store data to be passed on after the panel is done.

Callback method is invoked when the user closes the panel. Callback method receives `result` object, which contains two keys, `data` and `inputData`. You can use both. `data` is custom data set in code, while `inputData` has HTML form input values.

Optionally, you can set `okButton` to true, to have *OK* and *Cancel* buttons instead of the default *Close*. Pressing *OK* submits data and runs callback, while Cancel just closes the panel.


### Fetching data from the panel

There are three ways to fetch data from a HTML panel:

1) Storing an object (***note**: only an object*) into `Beat.data` inside your HTML. It will be returned in the callback alongside other data.

2) Using HTML inputs. Just remember to add `rel='beat'` attribute. The received object will then contain  `inputData` object, which contains every input with their respective name and value (and `checked` value, too).

3) Calling `Beat.call("javaScriptString")` inside the HTML sends code to be evaluated by the main plugin. **Note** that the JS parameter needs to be a string, ie. `Beat.call("Beat.log('Hello world');")`. 


### Example

```javascript
let htmlContent = "<h1>Hello World</h1>\
                   <input type='text' rel='beat' name='textInput'>\
                   <script>Beat.data = { 'hello': 'world' }</script>"

Beat.htmlPanel(
    htmlContent,
    600, 300,
    function (result) {
        /*
        
        In this case, callback receives:
        result = {
            data: { hello: 'world' },
            inputData: { name: 'textInput', value: '' }
        }
        
        */
        Beat.log(JSON.stringify(result))
        Beat.end()
    },
    true   // shows OK/Cancel buttons instead of plain Close
)
```







