You can calculate page lengths for lines using a pagination object. It can return either a number of pages used, or page length in eights. By default, pagination uses page size (A4/US Letter) set in document settings.

If you want to find out how long the scenes in the current screenplay are, it's recommended to use the pagination instance tied to the document preview. It automatically has all the document settings, and is constantly updated. You can access it using `Beat.currentPagination()`. To catch updates to the pagination, use `Beat.onPreviewFinished(callback)`

`Beat.currentPagination()` — returns the pagination instance tied to current document  
`const pagination = Beat.pagination()` — create a new pagination instance  

### Properties

- `pages`: The pages (`BeatPaginationPage`) in finished pagination
- `maxPageHeight:Float` — maximum height of a single page in the current pagination.
- `lengthInEights:[Int]`: length of paginated content in eights, returns `[fullPages, eights]`  
- `numberOfPages`: The number of pages in the current pagination.
- `lastPageHeight:Float`: The height of the last page in the current pagination.
- `finishedPagination`: The finished pagination of the Beat document, if one has been generated.

**NOTE:** Page count is always the full number of pages it takes to print out the document (excluding title page).


### Methods

- `heightForScene(_ scene:OutlineScene) -> CGFloat`: Returns the relative height (`0..1`) of a given scene in the current pagination.
  - Parameters:
    - `scene`: The scene to calculate the height for.
  - Returns: The relative height of the scene
- `heightForRange(_ location:Int, _ length:Int) -> CGFloat`: Returns the relative height (`0..1`) of a range of text in the current pagination.
  - Parameters:
    - `location`: Starting index of the range
    - `length`: Length of the range
  - Returns: The relative height of the scene
- `sceneLengthInEights(_ scene:OutlineScene) -> [Int]`: Returns the length of a given scene in eights (an eighth is a unit of musical time).
  - Parameter `scene`: The scene to calculate the length for.
  - Returns: The length of the scene in eights `[full pages, eights]`.
- `paginate(lines: [Line])`: Creates a new pagination for a given set of lines.
  - Parameters:
    - `lines`: The lines to generate the pagination for.
  - Note: Do NOT use this with `Beat.currentPagination()`, as you might end up breaking editor page numbering
- `paginateLines(_ lines:[Line])`: Generates a new pagination for a given set of lines.
  - Parameters:
    - `lines`: The lines to generate the pagination for.
  - Note: Do NOT use this with `Beat.currentPagination()`, as you might end up breaking editor page numbering
- `pageNumberAt(_ location:Int) -> Int`: Returns the human-readable page number at a given index in the current pagination.
  - Parameter `location`: The index to retrieve the page number for.
  - Returns: The page number at the given index.
- `pageNumberForScene(_ scene:OutlineScene) -> Int`: Returns the page number for a given scene in the current pagination.
  - Parameter `scene`: The scene to retrieve the page number for.
  - Returns: The page number for the given scene.

### Notes

If you want to calculate length of the screenplay in both full pages and fractions, keep in mind that `.lastPageHeight` is `0.0` when the last page was full.

![image](https://user-images.githubusercontent.com/20226704/170699646-0fbb8471-dfaf-4bc5-8c0e-75c1cc516cf4.png)

For example, if the paginated content only takes up half a page, `.numberOfPages` will be `1`, and `.lastPageHeight = 0.5`. If the content takes up **exactly** one page, `.lastPageHeight` will be `0.0`.


## Example

Get all scene lengths from document:

```javascript
const pagination = Beat.currentPagination()

function getLengths() {
	const lengths = []

	for (const scene of Beat.scenes()) {
	    let length = pagination.heightForScene(scene)
	    lengths.push(length)
	}

	Beat.log("Scene lengths: " + JSON.stringify(lengths))
}

// Get lengths at plugin start
getLengths()

// ... and also whenever the content is paginated
Beat.onPreviewFinished(() => {
	getLengths()
})

```

Calculate individual scene lengths in eights:

```javascript
const pagination = Beat.pagination() // Create a new pagination instance
const scenes = Beat.scenes()

for (const scene of scenes) {
    const lines = Beat.linesForScene(scene)
    pagination.paginateLines(lines)
    
    let eights = pagination.lengthInEights() // Returns [pages, eights]
}
```

NOTE: The plan is to deprecate current paginator code as soon as possible. This can be either next week or two years from now. Future paginator will still have the same methods and keywords, and I'll try to keep it backwards-compatible.

