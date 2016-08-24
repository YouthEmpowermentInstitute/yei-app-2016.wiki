- added correct meta tags to handle device screens
```html 
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
```
- Stripped out needless inline styles
    - All the headings were inline styled to `Verdana`. Every. Single. One.
- Added the `.noelipsis` class to the stylesheet. They added the class into the markup but didn't add the css. Easy fix :)
- On the Scholarships page, put all the collapsibles in the FAQ collapsible into a set to make it slightly neater. Also got rid of numerous enclosing `<div id="scholarshipsite">` divs that did nothing.