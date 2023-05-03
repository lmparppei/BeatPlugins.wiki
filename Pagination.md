You can calculate page lengths for lines using a pagination object. It can return either a number of pages used, or page length in eights. By default, pagination uses page size (A4/US Letter) set in document settings.

If you want to find out how long the scenes in the current screenplay are, it's recommended to use the pagination instance tied to the document preview. It automatically has all the document settings, and is constantly updated. You can access it using `Beat.currentPagination()`. To catch updates to the pagination, use `Beat.onPreviewFinished(callback)`

`Beat.currentPagination()` — returns the pagination instance tied to current document  
`const pagination = Beat.pagination()` — create a new pagination instance  
`pagination.paginateLines(lines)` — paginate given lines  
`pagination.numberOfPages` — full number of pages  
`pagination.pages` — array of pages, which in turn are arrays of line objects  
`pagination.lengthInEights` — page length in eights, returns `[fullPages, eights]`  
`pagination.setPageSize(0)` — set page size, 0 for A4, 1 for US Letter  
`pagination.lastPageHeight` — relative height taken up on the last page (`0.0` to `1.0`)  

`pagination.heightForScene(scene)` — returns RELATIVE (`0...1`) height of a scene on page  
`pagination.heightForRange(loc, len)` — returns RELATIVE (`0...1`) height of given range in paginated content  

**NOTE:** Page count is always the full number of pages it takes to print out the document (excluding title page).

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

