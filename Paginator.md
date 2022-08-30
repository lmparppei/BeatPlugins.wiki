You can calculate page lengths for lines using the paginator. It can return either a number of pages used, or page length in eights. By default, paginator uses page size (A4/US Letter) set in document settings.

`const paginator = Beat.paginator()` — create a new paginator instance  
`paginator.paginateLines(lines)` — paginate given lines  
`paginator.numberOfPages` — full number of pages  
`paginator.pages` — array of pages, which in turn are arrays of line objects  
`paginator.lengthInEights` — page length in eights, returns `[fullPages, eights]`  
`paginator.setPageSize(0)` — set page size, 0 for A4, 1 for US Letter  
`paginator.lastPageHeight` — relative height taken up on the last page (`0.0` to `1.0`)  

**NOTE:** Page count is always the full number of pages it takes to print out the document (excluding title page).

If you want to calculate length of the screenplay in both full pages and fractions, keep in mind that `.lastPageHeight` is `0.0` when the last page was full.

![image](https://user-images.githubusercontent.com/20226704/170699646-0fbb8471-dfaf-4bc5-8c0e-75c1cc516cf4.png)

For example, if the paginated content only takes up half a page, `.numberOfPages` will be `1`, and `.lastPageHeight = 0.5`. If the content takes up **exactly** one page, `.lastPageHeight` will be `0.0`.

To be sure that the page is full, you can check the item count using `paginator.pages[index].length`. If the page item array is not empty, you can be 99.9% sure that the page was completely filled up. Otherwise it's probably an empty page.

## Example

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

NOTE: The plan is to deprecate current paginator code as soon as possible. This can be either next week or two years from now. Future paginator will still have the same methods and keywords, and I'll try to keep it backwards-compatible.

