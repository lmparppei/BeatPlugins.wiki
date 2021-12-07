**NOTE:** Widgets are not yet available on the released version. This page is work in progress.

Plugins can register a widget are into the sidebar. Widgets are visible on the fourth tab, when any active widgets are running.

## Widget object

`const widget = Beat.widget(height)` — register a widget for the plugin  

Widgets can display either native UI elements, such as buttons and labels, or HTML content. Interacting with HTML content works like [[HTML Windows|Displaying HTML Content]], but native elements can be called right out of the plugin script.

`widget.addElement(uiElement)` — add new UI element  

### Drawing graphics

You can also register a custom drawing method. This method is called whenever the widget is redrawn.

```javascript
widget.onDraw(function (frame) {
    widget.rectangle(x, y, width, height, color)
});
```

Available drawing methods: 

`widget.rectangle(x, y, width, height, fillColor, strokeColor, strokeWidth)` — draws a simple rectangle 
`widget.roundedRectangle(x, y, width, height, cornerRadius, fillColor, strokeColor, strokeWidth)`— draws a rounded rectangle  
`widget.circle(x, y, radius, fillColor, strokeColor, strokeWidth)`— draws a rounded rectangle  

Color values are **strings** — either hex values, preceded by `#` (eg. `"#ff0000`) or standard Beat colors like `"red"`, `"blue"` etc.
You can leave most of the values out when not needed, or replace them by `null`. 

```javascript
widget.onDraw(function (frame) {
    // Draw a rectangle with a white border
    widget.rectangle(0, 0, 10, 10, null, "#ffffff", 1.0)

    // Draw a blue rectangle 
    widget.rectangle(2, 0, 10, 10, null, "#00ff00", 1.0)
});
```

## UI Elements

### Common methods

Every UI object has a set of common methods.

`element.frame` — frame of the object (`{ x: ..., y: ..., width: ..., height: ... }`)  
`element.setFrame(x, y, width, height)` — set position and size  
`element.remove()` — remove the object from view  

When creating a new UI element, you need to provide the action. It's a normal callback which is invoked when the element is either clicked, selected or its value is changed by the user.

### Button

`Beat.button(title, action, frame)` — returns a new button object  

`action` receives the button title.

### Dropdown

`Beat.dropdown(["Item Name", "Item Name 2", ...], action, frame)` — add a dropdown menu, returns dropdown object  

Dropdown method is run whenever an item is selected. The action receives currently selected item name.

`dropdown.selectItemWithTitle(title)` — select an item by title  
`dropdown.selectItemAtIndex(index)` — select an item by its index  

### Checkbox

`Beat.checkbox("Checkbox Label", function (checked, label), frame)` — returns a new checkbox object  

Action receives both `checked` value (after being clicked) and label name.


## Examples

Create a simple widget with a checkbox and a button.

```javascript
let widget = Beat.widget(60)

// Create a new button object
// Note that this is NOT added to the widget yet
let button = Beat.button("Button", 
    // Action runs when the button is clicked
    function (title) {
        Beat.log(title + " was clicked")
    },

    // Frame
    { x: 10, y: 0,  width: 100, height: 30 }
)

let checkbox = Beat.checkbox("Enable that button",
    function (checked) {
        // Enable button when the checkbox is ticked
        if (checked) button.enabled = true
        else button.enabled = false
    },

    { x: 10, y: 25, width: 100, height: 30 }
)

// Set default value as checked
checkbox.checked = true

// Add both UI elements to the widget
widget.addElement(button)
widget.addElement(checkbox)

```

Display simple chart with bars:
```javascript
let widget = Beat.widget(60)

widget.onDraw(function (rect) {
    // When you have wide elements, always try to make them relative to side bar width. 
    // Use the width of your widget to create relative values.
    let width = widget.frame.width * .8 - 20

    // Draw rectangles
    widget.rectangle(10,10, width, 8, "#ff00aa")
    widget.rectangle(10,25, width * .7, 8, "#00ffaa")    
    widget.rectangle(10,40, width * .5, 8, "#ddaa00")
})
```

