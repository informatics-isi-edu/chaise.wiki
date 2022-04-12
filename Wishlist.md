
# general
## common error handling

## markdown support
* casual-effects
  * https://casual-effects.com/markdeep/
  * https://casual-effects.com/markdeep/features.md.html
* marked - A markdown parser and compiler. Built for speed.
  * https://github.com/chjj/marked
  * the editor that uses it called simplemde
  * http://showdownjs.github.io/demo/

## Collect usage events to support user analytics
(formerly https://github.com/informatics-isi-edu/chaise/issues/6)

Integrate a third party usage analytics service (e.g., Google Analytics). We should be collecting key user events, such as: faceting behavior, browsing behavior, what data is being viewed, what attributes are being used in searches, when the user has to "enable" more facets because the default list wasn't enough, how long they spend on certain views, etc. etc. etc.

1. We should first come up with the initial list of events we want to capture;
2. Come up with a plan for how we will integrate this;
3. Review the plan before executing on it.

Some additional constraints:

1. We should probably write our own wrapper API around the analytics provider (e.g., GA) so that we can integrate with different analytics vendors;
2. Account details (e.g., the Google Analytics account where events are sent to) should come from a configuration, it should not be hardcoded to one operators GA account.
3. Operators/Administrators should be able to disable user event collection entirely for their own deployments.

### Interval check to verify session is still alive
(formerly https://github.com/informatics-isi-edu/chaise/issues/1444)

We discussed adding a polling function that will check the users session to see if it has changed. This can lead to a number of other feature improvements if we decide to add a session alive check in the background that talks with the server.

# recordset app


### update display annotation to include `show_empty`
Similar to `show_null` support but for `''` (empty string). Will remove the heuristics discussion for show_null from handling empty string too. Allows data modelers to customize both separately

### Provide statistical feedback on facet [#33](https://github.com/informatics-isi-edu/chaise/issues/33) 

There are several kinds of statistic that could be rendered graphically in facet widgets to help users understand the data.

* Distinct value distributions on sliders to help understand sparse ranges, e.g. dense areas where active values are clumped together vs. gaps where there is no further way to differentiate records with range filters.
* Total value distributions which additionally show how popular certain values are. This could be used on sliders, pick-lists, or even date pickers.
* For the above measures, there is a version that considers current filtering criteria and another that considers all records unfiltered. Some rendering methods might even display both statistics to highlight the difference between active and inactive records?
* Some combination of curve plots, coloration, or heatmap rendering techniques could be used to present these statistics within the different presentation modes. E.g. a 2D curve or bar-graph behind a slider; a per-element bar-graph or color mapping for pick list entries; a different color mapping for day boxes in date pickers; or even some kind of 2D curve within each day box for datetime pickers...
* We need to more carefully consider caching, precomputation, and aggregation of statistical results before attempting these sorts of features, since we are already seeing too many round-trips for chaise on typical databases.

### negation in faceting
(formerly https://github.com/informatics-isi-edu/chaise/issues/1356)

Allow for more complicated facet queries to be made by allowing users to search for something like "not column1 = value1".

### Facets should expand with more content
(formerly https://github.com/informatics-isi-edu/chaise/issues/1290)

When a facet is opened with 2 options, the height is fixed. When faceting criteria is removed, more options may be available but they won't show unless the facet is closed then opened again.

### have a distinct style for pre-selected filters
(formerly https://github.com/informatics-isi-edu/chaise/issues/1504)

# record app

### annotation to hide "add link"
(formerly https://github.com/informatics-isi-edu/chaise/issues/1229)

modify an existing annotation or create a new one to hide the add link above related tables

# recordedit app

### Show column comments in the form
(formerly https://github.com/informatics-isi-edu/chaise/issues/380)

Add a configurable option to show column comments inline in recordedit instead of the comment being hidden as a tooltip that users have to discover themselves.

### preview or diff before submission
(formerly https://github.com/informatics-isi-edu/chaise/issues/1145)

Add a preview of the submission data when the user clicks submit. Alternatively show a set of diffs instead.

### disable submit button
(formerly https://github.com/informatics-isi-edu/chaise/issues/1212)

Disable the submit button when no changes have been made.

# General refactoring

