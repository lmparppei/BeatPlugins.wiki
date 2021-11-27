# Beat Plugin API Wiki

Welcome to the Beat Plugin API wiki! 

Beat provides a a simple API to interact with the app, so users can write their own plugins and extensions using JavaScript.

A plugin can be either contained a single file (`Plugin.beatPlugin`) or live in a folder which contains a script file by the same name (ie. `Plugin.beatPlugin/Plugin.beatPlugin`. In the folder model, plugins can access supporting asset files, such as HTML templates.

The sample plugins included in this repository demonstrate basic logic behind plugins. The best way learn plugin development is to study the existing ones and refer to this Wiki.

If you are planning on creating your own plugins and are confused by this documentation, drop by the Beat Discord and ask for tips and tricks.

## Table Of Contents

* [[Getting started]]
* [[Document model]]
* [[API overview]]
* [[Accessing the editor]]
* [[Modal windows and prompts]]
* [[Displaying HTML content]]
* [[Resident plugins and listeners]]
* [[File access]]
* [[Paginator]]
* [[Printing]]
* Advanced
  * [[Parsing Fountain files]]
  * [[Background threading]]
* [[Plugin Guidelines]]