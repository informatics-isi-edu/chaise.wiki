The default styling for specific elements can be altered by adding a custom css file to the deployment folder. This folder path then must be added as the value for the `customCSS` in config option for [chaise-config.js](https://github.com/informatics-isi-edu/chaise/blob/master/doc/configuration.md). For example:

```javascript
 var chaiseConfig = {
     name: 'Sample',
     customCSS: '/assets/css/chaise.css'
}
```

Custom style classes with modified styling attributes can be added in `chaise.css`. Make sure to use same class names and hierarchy as described below to avoid any discrepancy.


## Changing chaise table styles
With the current HTML structure, it is possible to apply different styles to the table directive. There are a few key HTML ids/classes to be aware of:
 - `recordset` identifier (`#recordset`)
   - identifies (scopes) the HTML used only for the `recordset` application
   - should be specified when CSS rules are to be applied ONLY to `recordset` app
 - `recordset-container` class (`.recordset-container`)
   -  identifies the recordset directive container
   - should be specified when CSS rules are to be applied anywhere the recordset directive is used
   - this would be applied to all popups in `record` and `recordedit` as well
 - `rs-<table.displayname>` identifier (`#rs-<table.displayname>`)
   - identifies the record table directive
   - should be specified when CSS rules are to be applied anywhere a that named table appears
   - NOTE: currently will apply cross schemas if multiple tables with the same displayname exist in different schemas (the described enhancement below addresses this issue)

For the `#catalog/schema:table` defined above, the following rule can be used to apply styling to specific columns:
```
#recordset #rs-Specimen thead>tr>th:nth-child(3) {
  ...
}
```
   - This scopes the defined styling to the recordset application (`#recordset`)
     - without this, the rule would also apply to the related tables whenever they may appear in the `record`
     - or to the search popups in `recordedit` or `record`
   - This scopes it to only the `Specimen` table (`#rs-Specimen`)
   - adds the styling to the table header's 3rd child (`thead>tr>th:nth-child(3)`)
     - `nth-child(#)` allows any heading to be manipulated based on the order defined in the visible-columns annotation
     - we are using `thead` here because the HTML column element sizing for `<table>` relies on the properties of `thead>tr>th` before those defined for `tbody>tr>td`

## Custom Markdown Styles
Markdown component applies [github](https://github.com/sindresorhus/github-markdown-css/blob/gh-pages/github-markdown.css) css for all general purpose preview and content rendering. Here are some of the examples: 

```css
/* Sample chaise.css */

/* header font for h3 */
.markdown-container h3 {
  font-size: 1.25em;
}

/* style for list */
.markdown-container ul,
.markdown-container ol {
  padding-left: 2em;
}

.markdown-container ul ul,
.markdown-container ul ol,
.markdown-container ol ol,
.markdown-container ol ul {
  margin-top: 0;
  margin-bottom: 0;
}

.markdown-container li {
  word-wrap: break-all;
}

.markdown-container li>p {
  margin-top: 16px;
}

/* style for table */
.markdown-container table {
  border-spacing: 0;
  border-collapse: collapse;
}

.markdown-container table {
  display: block;
  width: 100%;
  overflow: auto;
  margin-top: 0;
  margin-bottom: 16px;
}

.markdown-container table th {
  font-weight: 600;
}

.markdown-container table th,
.markdown-container table td {
  padding: 6px 13px;
  border: 1px solid #dfe2e5;
}

/* style for code type markdown */
.markdown-container pre code {
  display: inline;
  max-width: auto;
  padding: 0;
  margin: 0;
  overflow: visible;
  line-height: inherit;
  word-wrap: normal;
  background-color: transparent;
  border: 0;
}
```

## Bootstrap styles

To make changes to Bootstrap styles, do not edit the bootstrap style sheet. Add your own file (usually named `custom.css`), add it to the `css` directory and link to it from your `<head>` tag _after_ the Bootstrap style sheet (this will make sure that custom styles override the Bootstrap styles):

```
 <link href="css/bootstrap.min.css" rel="stylesheet">
 <link href="css/custom.css" rel="stylesheet">
```