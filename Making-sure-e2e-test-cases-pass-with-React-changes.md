This document will focus on the process of making sure the existing e2e test cases are passing with the React implementation. Given that this is an ongoing process, this document is subject to change and is not finalized.

In practice, we should be able to use Protractor to test any website, regardless of whether it's using AngularJS. That's why our current goal is to ensure the existing test specs are properly working without needing to change the underlying test framework.

## Recommended process

@josh please explain how we should uncomment/comment, run individual test specs, and debug. I think you should link to existing docs for running test and test idioms. You don't need to add too much info here. Just a bullet list of what you think the students should know (so we don't have to repeat ourselves and can point them here)


## Common changes
While each spec will most probably require different changes, here we summarize all the common changes that need to be done:
- `browser.get` should be replaced by `ChaisePage.navigate`: The current test specs use `browser.get` to navigate new locations. Internally, this function waits for AngularJS before resolving the promise. That's why we introduced a `ChaisePage.navigate` function that can be used in place of `browser.get`.
- Some of the specs currently rely on jQuery. Since jQuery is not included anymore, we need to rewrite them to use plain JavaScript.
- In some cases, the selectors used in the tests are not valid anymore. This could be because of any of the following,
- We forgot to add a specific class or id to the element. So you should add the id/class to the element.
- We intentionally changed the id/class attached to the element, so the selector should change.
The selector was based on custom AngularJS directive tags and should be rewritten.


