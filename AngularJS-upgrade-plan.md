AngularJS 1.7 support will end on Dec 30, 2021 (they stopped adding features to AngularJS in July 2018!) and we’re even using angular 1.6.9.  If we upgrade, it will make the process of hiring easier too (it’s almost impossible to find someone with AngularJS exp now). So this document will focus on how we can upgrade our stack and what are the alternatives that we can go with. 

_We should organize this document later. For now, we're just adding topics that we find along the way, without worrying about organizing them._

## Other dependencies
While upgrading Angular, we might need/want to upgrade other dependencies as well. We haven't updated most of the following dependencies solely because of AngularJS (or some of them have already been deprecated and we might want to upgrade those as well):

### UI Bootstrap

This plugin is allowing us to easily use Bootstrap components in AngularJS. The components that are used in chaise are:

- Accordion: faceting, related section, toc section).
- Dropdown: Export button, profile button, boolean input, navbar
- Tooltip
- Modal

While migrating from AngularJS we need to either find an alternative for this plugin, or implement these ourselves. The new plugin might only support newer versions of Bootstrap and because of that we might have to make some UI changes or update Bootstrap as well. We're currently using 3.x version that [has reached its end of life on July of 2019](https://github.com/twbs/release). If we want to go With Angular for example, we could use [ng-bootstrap](https://ng-bootstrap.github.io/#/home) that is build on top of Bootstrap 4.

### Plotly

Whatever tool that we use, we should be able to easily find a wrapper for Plotly in it. Implementing one is easy too.

### jQuery

It's mainly used in testing and some cases in Chaise/deriva-webapps. We're using an updated version and as long as it doesn't interfere with the client framework that we're using, it should be good.

### Spectrum

This is a color picker that I used in recordedit. It's based on jQuery and to make it work I had to write a very simple wrapper for it. Doing the same thing in another framework shouldn't be difficult.

### Protractor

Protractor can be used by any client framework. We might encounter some issues with the Protractor itself relatively soon since we're still using Protractor 5.x (because of await/sync syntax). Upgrading Protractor or finding an alternative for it should be seen as its own separate issue.


# Upgrade plan criteria

What we're looking for,
- Our goal is to upgrade Chaise while delivering new features and fixing bugs. So whatever we choose, we have to make sure we can gradually upgrade our apps to it. So whatever we choose should work side-by-side with AngularJS.
- We're not going to move Chaise to server side yet. So our solution, like the current one, should be only client-side.


## Alternatives

Useful links:
  - https://rubygarage.org/blog/best-javascript-frameworks-for-front-end
  - https://www.simform.com/ember-vs-angular/
  - https://vuejs.org/v2/guide/comparison.html
  - https://www.simform.com/why-use-react/
  - https://www.sitepoint.com/react-vs-angular/


### Angular

- https://angular.io/guide/upgrade
- Specific steps for upgrade
- More restrict on the structure and patterns
- Requires typescript (it could be a good or bad thing)
- All major releases are supported for 18 months (6m active support, 12m LTS)
  - Latest stable release (11.0.0): Nov 2020
  - Active ends: May 2021
  - LTS ends: May 2022
- Migration examples: 
  - https://agilie.com/en/blog/case-study-how-to-migrate-from-angularjs-to-angular
  - https://dev.to/psamim/steps-for-upgrading-angularjs-to-angular-9-5508


### React

- On it's own React is just the view. Requires extra frameworks to fully replace AngularJS (Redux, etc)
- The logic and template are are added in a JSX file.
- Functional programming paradigm.
- Most popular JS framework and easy to learn.
- Can co-exist with AngularJS.
- Latest release (17): Nov 2020 the major release before it was on Sep 2017
- Migration examples:
  - https://dev.to/kaplona/angularjs-to-react-migration-184g
  - https://react-bootstrap.github.io/


### VueJS

- Less strict than Angular
- Less learning curve than Angular
- Can co-exist with Angular
- Much smaller than Angular
- Can co-exist with AngularJS.
- 18 months LTS for each release + another 18 months for security patches.
- Latest version 3 (Sep 2020), dropped support for IE11. 
- Migration examples:
  - https://exmachina.ch/tech/migrating-angular-to-vue/
  - https://labs.thisdot.co/blog/why-you-should-consider-migrating-from-angularjs-to-vue


### Ember

- 


We should find more information, but based on what I gathered so far, upgrading to Angular is the path of least resistance.  There is a ton of documentation on how to upgrade. The official angular document has one too: https://angular.io/guide/upgrade

Angular allows hybrid apps, so we should be able to gradually upgrade from AngularJS to angular. Based on the document that I mentioned, we can even just start preparing our apps without doing too much change. Like changing the file structure, or deploying a proper module loader. I think we should be able to streamline it and deliver features while upgrading to angular too.

We also could start by just upgrading simpler web-apps and then gradually upgrading Angular apps. 



