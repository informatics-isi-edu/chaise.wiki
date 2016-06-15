Here are some requirements to start us off:

**General**
- [ ] Use ermrestjs to consume and manipulate data from ERMrest
- [ ] Don't put all modules, services, factories, controllers into one big file; it can get rather difficult to scan as the app grows.
- [ ] Use [`controllerAs` syntax](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#controllers) when possible

**Setting Up the App / Config & Run Blocks**
- [ ] When parsing the URL to determine the requested entity, Common tasks like getting the catalog number, schema name, and table name, and getting  should be put into `common/`.
- [ ] Use `$rootscope` instead of a `context` value provider to store global variables such as the catalog number, schema name, table name, etc.
 - Be careful to only store globals and constants needed across the entire app.`$rootscope` should be treated as a read-only data store after config and run has executed.

**Error Handling**
- [ ] Do not show a spinning spinner when an entity can't be found. Show a more helpful message to the user.
- [ ] Use the `AlertsService` in `common/` to display alerts.