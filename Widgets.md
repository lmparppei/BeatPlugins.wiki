**NOTE:** Widgets are not yet available on the released version. This page is work in progress.

You can add widgets into the sidebar. They become visible on the fourth tab, when any active widgets are running.

`const widget = Beat.widget(height)` — register a widget for the plugin  

## Widget object

Widgets can display either native UI elements, such as buttons and labels, or HTML content. Interacting with HTML content works like [[HTML Windows|Displaying HTML Content]], but native elements can be called right out of the plugin script.

### Drawing graphics

You can also register a custom drawing method. This method is called whenever the widget is redrawn.

```javascript
widget.draw(function (frame) {
    widget.rectangle(x, y, width, height, color)
});
```

Available drawing methods:
`widget.rectangle(x, y, width, height, color)` — draws a simple rectangle with a hex color (eg. `"#ff00aa")`  


## UI Elements

### Common methods

Every UI object has a set of common methods.

`element.frame` — frame of the object (`{ x: ..., y: ..., width: ..., height: ... }`)  
`element.setFrame(x, y, width, height)` — set position and size  
`element.remove()` — remove the object from view  

### Label

`let label = widget.addLabel(title, color, frame)` — add a new label, returns label object  
`label.hexColor` — text color for the label  

### Button

`widget.addButton(title, method, frame)` — add a new button, returns button object  

### Dropdown

`widget.addDropdown(["Item Name", "Item Name 2", ...], method, frame)` — add a dropdown menu, returns dropdown object  

Dropdown method is run whenever an item is selected. The action method receives currently selected title as the argument.

`dropdown.selectItemWithTitle(title)` — select an item by title  
`dropdown.selectItemAtIndex(index)` — select an item by its index  


