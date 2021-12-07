**NOTE:** Widgets are not yet available on the released version. This page is work in progress.

You can add widgets into the sidebar. They become visible on the fourth tab, when any active widgets are running.

`const widget = Beat.widget(height)` — register a widget for the plugin  

## Widget object

Widgets can display either native UI elements, such as buttons and labels, or HTML content. Interacting with HTML content works like [[HTML Windows|Displaying HTML Content]], but native elements can be called right out of the plugin script.

`widget.addLabel(title, color, frame)` — add a new label, returns label object  
`widget.addButton(title, method, frame)` — add a new button, returns button object  

You can also register a custom drawing method:  
```javascript
widget.draw(function (frame) {
    widget.rectangle(x, y, width, height, color)
});
```
