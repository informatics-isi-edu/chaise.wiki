##General##
- [ ] Use ermrestjs to consume and manipulate data from ERMrest
- [ ] Don't put all modules, services, factories, controllers into one big file; it can get rather difficult to scan as the app grows.
- [ ] Use [`controllerAs` syntax](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#controllers) when possible
- [ ] All special characters in the column names and values shown in the URL are escaped properly. [spec](https://github.com/informatics-isi-edu/chaise/issues/373)

##Setting Up the App / Config & Run Blocks##
- [ ] When parsing the URL to determine the requested entity, Common tasks like getting the catalog number, schema name, and table name, and getting  should be put into `common/`.
- [ ] Use `$rootscope` instead of a `context` value provider to store global variables such as the catalog number, schema name, table name, etc.
 - Be careful to only store globals and constants needed across the entire app.`$rootscope` should be treated as a read-only data store after config and run has executed.

##Error Handling##
- [ ] Do not show a spinning spinner when an entity can't be found. Show a more helpful message to the user.
- [ ] Use the `AlertsService` in `common/` to display alerts.

##Main Entity##
- [ ] Display the record title
- [ ] The main entity’s columns show the correct title if the column has the display name annotation (e.g. `2015:display` column annotation contains the `name` property)
- [ ] Null columns should not be displayed
- [ ] Show the main entity’s visible columns. Columns with the `2015:hidden` or `2016:hidden` annotation should be hidden.
- [ ] By default, display the main entity’s attributes according to the order defined in the database. If a “column orderby” annotation exists, display the attributes by the order specified in the annotation.
- [ ] Show a tooltip if a column of the main entity a tooltip annotation. The tooltip should appear when moused over. The tooltip annotation is specified in the column definition’s `comment` property.
- [ ] Values for columns with a hyperlink annotation (e.g. `2015:url`) should be displayed as a link with the presentation pattern described in the hyperlink annotation
- [ ] Show an Edit button/link that links to the recordedit app (#402)


##Referenced Tables##
**Table Presentation**
- [ ] When no annotation is specified, table layout is used as a default.
- [ ] Showing all referenced tables unless table has 0 rows. If a table has 0 rows, show a (0) count in the title. Table title should show correct number of rows always
- [ ] Table title has the correct display name if it has display name annotation
- [ ] Table column header showing the correct name if it has display name annotation
- [ ] Visible columns are shown, hidden columns are not shown per the `hidden` annotation
- [ ] Columns with hyperlink annotation: 1) Link using valid presentation patterns. 2) Hidden if pattern evaluation results to null or contains "null".

**Embedded Presentation**
- [ ] Check the annotation of the table with the foreign key. if `2015 URL` is present in the column annotation and `presentation=embed`, then display as iframes.
- [ ] If `presentation=download`, then present a download button that allows users to download files according to the specified pattern.
- [ ] If table has `iFrame` annotation, iFrames are loading the valid pages




