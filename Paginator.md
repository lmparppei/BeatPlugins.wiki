You can calculate page lengths for lines using the paginator. It can return either a number of pages used, or page length in eights. By default, paginator uses page size (A4/US Letter) from the print dialog.

`const paginator = Beat.paginator()` — create a new paginator instance  
`paginator.paginateLines(lines)` — paginate given lines  
`paginator.numberOfPages` — full number of pages  
`paginator.lengthInEights` — page length in eights, returns `[fullPages, eights]`  
`paginator.setPageSize(0)` — set page size, 0 for A4, 1 for US Letter  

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

