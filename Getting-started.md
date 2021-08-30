## Writing a Basic Plugin

Plugins are written in pure JavaScript. You can access Beat using an object called `Beat`.

### Plugin File

Select *Tools → Plugin Library* and click on the folder icon on the right. This will open up your local plugin folder. Create a folder called 
`Your Plugin.beatPlugin` and a new empty file with the same name under it (`Your Plugin.beatPlugin/Your Plugin.beatPlugin`). When you close the Plugin Library, a new plugin will appear under *Tools* called *Your Plugin*.

### Writing the Code

*Note: See the included samples to get a general idea on how plugins are written*

This code gets an input from the user and adds it at the end of current document.

```javaScript
let characterName = Beat.prompt("Character name", "The name of your character", "Doe")
let dialogue = Beat.prompt("Line of dialogue", "What should they say?", "Hello World!")

// Do nothing if the user didn't give any input
if (!dialogue.length || !characterName.length) return;

// Get the length of text
let idx = Beat.getText().length

// Add a dialogue block at the end of document
Beat.addString("\n\n" + characterName.toUpperCase() + "\n" + dialogue + "\n\n", idx)
```

Writing plugins is this easy! You can now expand your creation and do weird and wonderful tools for yourself and others to enjoy.

## Distributing Plugins

When you are done with your plugin, either zip it and distribute to users as-is, submit a pull request into this repository, or send it via e-mail to get it featured in the Plugin Library.