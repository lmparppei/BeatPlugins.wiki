Beat parser uses `Line` and `Scene` objects to store the screenplay content. To manipulate the document, you make direct changes to the plain-text screenplay content and parse your changes. `Line` object contains useful information about the parsed line, such as line type, position, if it is a Title Page element etc. `line.string` contains the plain-text contents.

`Scene` is more of an abstraction. It's used to determine where a scene starts, its total length in characters, its color and if it is visible or not. `scene.string` property contains the scene heading. A `Scene` object can be either a normal scene heading, section heading (of any level) or a synopsis line. You can filter out sections and synopsis lines by using `Beat.scenes()`.

You **cannot** add text by manipulating these objects, and the plugin API won't let you do that, either, as the values are read-only. If you want to add, remove or replace some text in the screenplay, you will need to add it manually using indexes.


## Manipulating plain-text content

`Beat.addString(String, index)` – add string at some index  
`Beat.replaceRange(index, length, string)` – replace a range with a string (which can be empty to remove text)  

Any changes you make are directly represented in the `Line` objects. That's why you can iterate through lines, make changes on the run, and the positions are kept up to date during iteration, as long as you don't add multiple lines.
  
## Accessing parsed content

### Lines

**PLEASE NOTE:** You can't just make changes to the line string objects. Every change to the screenplay has to go through the parser, which means using `Beat.addString`, `Beat.replaceRange` etc. to change the document. Never change the values, just read them.

`Beat.lines()` array contains all the lines in the script as objects. This is not a copy of the array, but the actual line array from parser.

A line object contains multiple values, including but not limited to:

`line.string` — string content  
`line.position` — starting index of line  
`line.textRange` — range of the line (`{ location: ..., range: ... }`)  
`line.range` — full location and length INCLUDING line break  
`line.type` — returns an integer value, matches `Beat.type` values  
`line.typeAsString()` — returns type as string, "Heading" / "Action" / "Dialogue" / "Parenthetical" etc.  
`line.isTitlePage()` — true/false  
`line.isInvisible()` — true/false  
`line.cleanedString()` — non-printing stuff removed  
`line.stripFormatting()` – non-printing suff and any Fountain formatting removed  
`line.omitted`— true/false  
`line.note` — if the line is a note (wrapped in `[[]]`), true/false  
`line.clone()` — make a copy of the line, detached from the parser  

#### Examples

Iterate through lines:
```javascript
for (const line of Beat.lines()) {  
    // Do something  
}  
``` 

Finding out line type 
```javascript
for (const line of Beat.lines()) {  
    // New method for finding out line type (**NOTE:** Only available in Beat 1.92.2)  
    if (line.type == Beat.type.heading) {
        // This line is a scene heading
    }

    // Classic, string-based method
    if (line.typeAsString() == "Character") {
        // This line is a character cue
    }
}  
``` 

#### Valid line types

**Note:** These values are available from Beat 1.92.2 onwards.  

You can either get the line type using `line.typeAsString()`, which returns a human-readable version of the type, such as `"Heading"`, `"Character"`, `"Action"` etc., or using `line.type` which is an integer value.

Integer values can be matched against `Beat.type`:

```javascript
if (line.type == Beat.type.action) { }
```

Valid line types:  

`Beat.type.empty` — empty line  
`Beat.type.action` — action  

`Beat.type.character` — character cue  
`Beat.type.parenthetical` — parenthetical line  
`Beat.type.dialogue` — dialogue  
`Beat.type.dualDialogueCharacter` — dual dialogue character cue  
`Beat.type.dualDialogueParenthetical` — dual dialogue parenthetical line  
`Beat.type.dualDialogue` — dual dialogue  

`Beat.type.transition` — transition  
`Beat.type.lyrics` — lyrics  
`Beat.type.pageBreak` — forced page break (`===`)   
`Beat.type.centered` — centered text (`> text <`)

`Beat.type.synopsis` — synopsis line (`= Synopsis`)  
`Beat.type.section` — section (`# Section`)  

Title page types:

`Beat.type.titlePageTitle` — Title  
`Beat.type.titlePageAuthor` — Author  
`Beat.type.titlePageCredit` — Credit *("by", "par" etc.)*  
`Beat.type.titlePageSource` — Source (based on)  
`Beat.type.titlePageContact` — Contact info  
`Beat.type.titlePageDraftDate` — Draft date  
`Beat.type.titlePageUnknown` — A custom title page field  

### Scenes

`scene.line` – line object which begins the scene (ie. heading)  
`scene.position` — starting index  
`scene.length` — scene length in characters  
`scene.string` — scene heading (eg. INT. HOUSE - DAY)  
`scene.color` — scene color as string  
`scene.omited` — true/false  
`scene.storylines` — storylines for the scene  
`scene.sectionDepth` – depth of a section element  
`scene.typeAsString()` — scene type (heading, section, synopse)  

#### Examples

Iterate through the outline (includes sections and synopsis markers):  
```javascript
for (const scene of Beat.outline()) {
    // ...
}
```

Iterate through **scenes only**:  
```javascript
const scenes = Beat.scenes()
for (const scene of scenes) {
    // ...
}
```

**NOTE**: Avoid calling `Beat.scenes()` and `Beat.outline()` too often. Both build the whole outline from scratch and can slow down your performance. If possible, save the structure into a variable in the beginning: `const scenes = Beat.scenes()`
  

## Paginator

You can calculate page lengths for lines using the paginator. It can return either a number of pages used, or page length in eights. By default, paginator uses page size (A4/US Letter) from the print dialog.

`const paginator = Beat.paginator()` — create a new paginator instance  
`paginator.paginateLines(lines)` — paginate given lines  
`paginator.numberOfPages` — full number of pages  
`paginator.lengthInEights` — page length in eights, returns `[fullPages, eights]`  
`paginator.setPageSize(0)` — set page size, `0` for A4, `1` for US Letter  

Calculate individual scene lengths in eights:

```javascript
const paginator = Beat.paginator() // Create new paginator instance
const scenes = Beat.scenes()

for (const scene of scenes) {
    const lines = Beat.linesForScene(scene)
    paginator.paginateLines(lines)
    
    let eights = paginator.lengthInEights() // Returns [pages, eights]
}
``` 

**NOTE**: Plan is to deprecate the current paginator as soon as possible. This can be either next week or two years from now. Future paginator will still have the same methods and keywords, and I'll try to keep it backwards-compatible.
  