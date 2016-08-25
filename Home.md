## Change Log

- added correct meta tags to handle device screens
```html 
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
```
- Created local `css` and `js` files
- Stripped out needless inline styles
    - All the headings were inline styled to `Verdana`. Every. Single. One.
- Added the `.noelipsis` class to the stylesheet. They added the class into the markup but didn't add the css. Easy fix :)
- Got rid of numerous enclosing `<div>`s that did nothing. In many places in the financial aid section, there would be `<div>`s with an `id` around a `collapsible` but no `CSS` class or triggers to go with it.
- Content edits to a few of the credits pages
- Added `target="_blank"` to all web links
- On `College Comparisons`, reduced the `font-size` of the navbar items because the words were too long and overflowing. Also added `Technical /` to `Trade Schools` so that it would take up three lines like all the others. 
