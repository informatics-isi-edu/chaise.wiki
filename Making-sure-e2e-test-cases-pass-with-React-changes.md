This document will focus on the process of making sure the existing e2e test cases are passing with the React implementation. Given that this is an ongoing process, this document is subject to change and is not finalized.

In practice, we should be able to use Protractor to test any website, regardless of whether it's using AngularJS. That's why our current goal is to ensure the existing test specs are properly working without needing to change the underlying test framework.

## Recommended process

@josh please explain how we should uncomment/comment, run individual test specs, and debug. I think you should link to existing docs for running test and test idioms. You don't need to add too much info here. Just a bullet list of what you think the students should know (so we don't have to repeat ourselves and can point them here)

This section is intended for migrating existing test cases to work with the React application that were initially written for the AngularJS application. For setting up the testing environment and writing new tests, please see the [e2e test setup](e2e-test.md) and the [e2e test writing](e2e-test-writing.md) guides.

To test an individual spec, go to makefile, comment etc
...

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
While each spec will most probably require different changes, here we summarize all the common changes that need to be done:
- `browser.get` should be replaced by `ChaisePage.navigate`: The current test specs use `browser.get` to navigate new locations. Internally, this function waits for AngularJS before resolving the promise. That's why we introduced a `ChaisePage.navigate` function that can be used in place of `browser.get`.
- Some of the specs currently rely on jQuery. Since jQuery is not included anymore, we need to rewrite them to use plain JavaScript.
- In some cases, the selectors used in the tests are not valid anymore. This could be because of any of the following,
- We forgot to add a specific class or id to the element. So you should add the id/class to the element.
- We intentionally changed the id/class attached to the element, so the selector should change.
The selector was based on custom AngularJS directive tags and should be rewritten.


