This document will focus on the process of making sure the existing e2e test cases are passing with the React implementation. Given that this is an ongoing process, this document is subject to change and is not finalized.

In practice, we should be able to use Protractor to test any website, regardless of whether it's using AngularJS. That's why our current goal is to ensure the existing test specs are properly working without needing to change the underlying test framework.

## Useful links

Here you can find all the test-related documents that we have:
- [End to End testing](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test.md): The main document that explains how you can run or debug test cases. You can find a simplified version of this document [here](https://github.com/informatics-isi-edu/chaise/wiki/How-to-install-Chaise-ERMrestJS-from-you-local-machine#running-ermrestjs-and-chaise-tests).
- [Writing End to End Test cases](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test-writing.md): This document will go over all the things that you should know while writing test cases. While we're not adding new test cases as part of the migration, we should ensure we're following the guidelines.
- [Test FAQ](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/test-faq.md): Goes over the issue/questions that were recurring. 

## Recommended process
In this section, we will go over how you can run individual specs and how you should go about fixing the tests.

### Setup
Before running test cases, follow the installation guide on properly deploying the chaise and installing the test dependencies. The following is how I recommend going about this (assuming all the required env variables are properly defined):

- Install the test dependencies first by calling `make deps-test`. Other than installing the node modules, this command will also update the Chrome web driver we're using for testing. If the web driver installation fails, run `make update-webdriver`, which will only attempt updating the Chrome web driver.
- Install chaise by doing `make dist-wo-deps && make deploy`. It's essential that you don't install dependencies again. Running `make dist` will install dependencies for production mode and remove all the test-related dependencies. So avoid calling it.

### Running test cases
While we have specific `make` targets to run test cases, you need more granular control over the running specs during migration. To do so, we recommend directly calling the protractor with the specific config file.

For example, assume you're tasked with ensuring [navbar's `base-config.spec.js`](https://github.com/informatics-isi-edu/chaise/blob/master/test/e2e/specs/all-features/navbar/base-config.spec.js) can run in React branch. You should first find the closest `protractor.config.js` file to it. Using the `specs` property, these config files will specify which spec files should be called. In the navbar example, the config is not customizing the `specs` property; therefore, all the `*.spec.js` files under this directory will be called. But [in this example](https://github.com/informatics-isi-edu/chaise/blob/master/test/e2e/specs/delete-prohibited/recordset/ind-facet.conf.js), you can see how the `specs` is defined to specify which specs should run.

Internally our `make` targets use these config files and run them against the installed `protractor`. For our current purpose, we're going to do the same by running the following:
```
npx protractor <config-file-location>
```
In this case, it would be
```
npx protractor test/e2e/specs/all-features/navbar/protractor.conf.js
```

You can also use a similar method to initiate a inspector where you can add break points in the code. For more info please refer to [here](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test.md#debugging).

### Evaluation and what to do with failures

Test cases that were evaluated already (mainly the recordset tests `test/specs/*/recordset/*.spec.js`) will have test cases commented out with a `TODO` proceeding them explaining what feature the test case relies on or what bug is present in the code causing the test case to fail. While working through test cases, part of evaluating why a test case is failing is to make sure that the feature the test is verifying is implemented. If the feature is not implemented, the test case should be commented out with a `TODO` written in a comment before explaining what feature/bug is preventing it from passing.

When a test case is failing, the output in the terminal will tell you information about which test case and why it's failing. It could be failing for any number of reasons, most commonly either an expectation will fail or an error/timeout will be thrown during a `browser.wait` call. When an expectation fails, look at the failure message associated with the expectation and find the associated `it(...)` case with that message. Expectations might fail for a number of reasons:
 - Trying to count elements on the page and the count is different
 - Text being displayed is not the same, either because of spelling, capitalization, or HTML structure changing
 - Element selector is for a different element now, might not have been specific enough

When an error or timeout occur, the output (usually a stack trace) will generally be multiple lines and have a line that points to one of our `.spec.js` files. It will look similar to this:
`    at /Users/jchudy/workspace/chaise/test/e2e/specs/delete-prohibited/recordset/ind-facet.spec.js:667:29`

This tells you the line number in the listed file where the error can be debugged from. The error could be for different reasons, but often they are one of the following cases:
 - The element we selected fails the "wait" condition (for instance wating for x rows but only x-1 are present)
 - an error occurred in the app that caused a modal error dialog to popup and blocks interaction between selenium and the browser
 - functions in test environment throw errors


## Common changes
While each spec will most probably require different changes, the fix might be a change to the test case or the code being deployed. Here we summarize all the common changes that need to be done:
- `browser.get` should be replaced by `ChaisePage.navigate`: The current test specs use `browser.get` to navigate new locations. Internally, this function waits for AngularJS before resolving the promise. That's why we introduced a `ChaisePage.navigate` function that can be used in place of `browser.get`.
- Loading and initializing a react application is slightly different so some places might need to have a `browser.wait()` added to verify the content we are testing has loaded/rendered
- Some of the specs currently rely on jQuery (`$`). Since jQuery is not included anymore, we need to rewrite them to use protractor/selenium selectors or plain JavaScript.
- In some cases, the selectors used in the tests are not valid anymore. This could be because of any of the following,
  - We forgot to add a specific class or id to the element. So you should add the id/class to the element.
  - We intentionally changed the id/class attached to the element, so the selector should change.
  - The HTML structure is different now. Angular directives created their own HTML `tags` where react components use the HTML `tags` defined within the component
  - The selector was based on custom AngularJS directive tags and should be rewritten, one example uses `by.repeater` which is only valid for angular
  - Update the text in the code or expect condition depending on if the functionality in the browser is within the requirements and consistent with master
    - For instance, one text case expected "Displaying\nall X records" but the UI was showing "Displaying all\nX\nrecords". In this case, the old test case was testing that the text was correct but not the "spacing". I decided to update the test expectation instead of changing the UI to remove the whitespace character between "Displaying" and "all".
  - Testing tooltips used to be done by selecting the `uib-tooltip` attribute (`element.getAttribute('uib-tooltip')` and checking that value was expected. This attribute is no longer present so testing tooltips needs to be done a little differently.
    - To fix these tooltip tests, we nee to perform a mouseMove to the element with the tooltip, wait for the tooltip to show, verify the contents of the tooltip element, then doing another mouseMove to hide the tooltip so continued testing won't be obstructed. Examples of this can be found in `test/specs/all-features-confirmation/recordset/presentation.spec.js`.




