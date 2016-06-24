This is a guide for people who develop Chaise. Because this is not an exhaustive guide, consider looking through @johnpapa's [Angular 1 style guide](https://github.com/johnpapa/angular-styleguide/tree/master/a1) to understand the spirit and conventions of Angular development.

### Dev Practices
* Use `controllerAs` syntax instead of `$scope` whenever possible and refrain from using `$rootscope`
* Angular allows for users to define a module and later extend that module with new **services**, **controllers**, **factories**, **providers**, and so on. These other components should be defined in separate files to avoid having one single `*.app.js` file.

**Extracting `common` code**
- When writing functionality that can already be found in another part of Chaise, that's usually a good candidate for pulling this functionality out and into the `chaise/common` folder. Instead of refactoring the common functionality out of an app, a good practice is to simply copy the existing functionality into the `common` folder and then have the existing functionality call the code in `chaise/common`. Actual refactoring will occur in a later cycle. This minimizes disruptions to existing apps and encourages code reuse.
- An example: I'm working on a Feature X for the Data Entry app, and this function has been already been written into the Search app. Instead of duplicating the function in both Data Entry and Search, I copy the code for Feature X from Search into `chaise/common` and genericize the function as necessary. In Data Entry, I simply call the code in `chaise/common` to get Feature X. In Search, the function's body is replaced with a call to the Feature X function in `chaise/common`.

**Catch-all**
- Every time a promise is called, always use the catch for error case and catch_all function e.g. 
```
catch_all() /* catch all error cases service */
.then(handle_success, null).catch(handle_my_errors).catch(catch_all);
/* or */
.then(handle_success).catch(handle_my_errors).catch(catch_all);

```

- In other cases: call a wrapper function that will wrap your function with catch_all
```
catcher(call_back_function);  
/* Jessie: add the rest of the code snippet here */

```

**One-Time Binding**
- Use one-time binding for improved performance.
- If you know an Angular expression won't change its value after the first digest (e.g. displaying an ERMrest table name), prepend the binding with `::` to benefit from one-time binding. For more details about this, see the One-Time Binding section of the [doc on Angular expressions](https://docs.angularjs.org/guide/expression).