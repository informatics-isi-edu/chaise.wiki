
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
### Inconsistent "display" column annotation behavior between Search and Record pages.https://github.com/informatics-isi-edu/chaise/issues/391. 

### showing wrong search result temporarily [#214](https://github.com/informatics-isi-edu/chaise/issues/214)
It appears like Chaise may be making a redundant display request.  The following actions on facebase.org show the issue:

click “start from scratch” link on home page
Enter “Msx1” in “Search within attributes” field
Select “Mouse Gene” attribute
Click “MSX1” checkbox
The results table briefly shows 641 results and then shows 10 results.

### Update the supported annotations in Chaise per the revised guidelines in ERMrest docs  [#129](https://github.com/informatics-isi-edu/chaise/issues/129)

See ermrest doc:
https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md

Having these lined up with the new annotations is important to our active use cases that now have to set the old annotations and the news ones so that different pages in chaise will display consistently. 

### update display annotation to include `show_empty`
Similar to `show_null` support but for `''` (empty string). Will remove the heuristics discussion for show_null from handling empty string too. Allows data modelers to customize both separately

### Provide statistical feedback on facet [#33](https://github.com/informatics-isi-edu/chaise/issues/33) 

There are several kinds of statistic that could be rendered graphically in facet widgets to help users understand the data.

* Distinct value distributions on sliders to help understand sparse ranges, e.g. dense areas where active values are clumped together vs. gaps where there is no further way to differentiate records with range filters.
* Total value distributions which additionally show how popular certain values are. This could be used on sliders, pick-lists, or even date pickers.
* For the above measures, there is a version that considers current filtering criteria and another that considers all records unfiltered. Some rendering methods might even display both statistics to highlight the difference between active and inactive records?
* Some combination of curve plots, coloration, or heatmap rendering techniques could be used to present these statistics within the different presentation modes. E.g. a 2D curve or bar-graph behind a slider; a per-element bar-graph or color mapping for pick list entries; a different color mapping for day boxes in date pickers; or even some kind of 2D curve within each day box for datetime pickers...
* We need to more carefully consider caching, precomputation, and aggregation of statistical results before attempting these sorts of features, since we are already seeing too many round-trips for chaise on typical databases.

### Allow user to choose different presentations for facet controls
(formerly https://github.com/informatics-isi-edu/chaise/issues/32)

The code currently seems to largely map ermrest column types to presentation methods. However, some of the presentation models are equally valid for some types depending on use-case.

1. Conceptually, a slider can work for any ordered type including numbers, times, dates, datetimes, and even strings since they have lexicographic ordering.
2. A text-entry box can be useful for pretty much any type.
3. The pick-list is also valid for any small set of values.

In addition to the heuristic pick-list presentation, it would be helpful to allow a user to toggle different presentations at runtime or even save personal preference settings of some kind.

I would also like to see boolean support in the form of Yes/No radio buttons. This should be the default for boolean types in the discovered schema, and perhaps a configurable automatic option via annotation for integer types that range between 0 and 1 only.

(related issue formerly https://github.com/informatics-isi-edu/chaise/issues/1186)

Create a facet type that allows for free text searching.

### Search in Chiclet box...
(formerly https://github.com/informatics-isi-edu/chaise/issues/35)

Users have expressed a desire to have a more obvious google search like first experience with interface. Need to figure out how to make an obvious search box that blends smoothly with faceting.

### Update chaise/search per the faceting heuristics and recommended ERMrest annotations
(formerly https://github.com/informatics-isi-edu/chaise/issues/63)

We have recently specified a new set of recommended ERMrest annotations and heuristics specific to Chaise presentation behaviors.

Generally see:

https://github.com/informatics-isi-edu/chaise/blob/master/doc/heuristics.md

Specific to the faceting heuristics see this section:

https://github.com/informatics-isi-edu/chaise/blob/master/doc/heuristics.md#facet-presentation

### Default Active Facets
(formerly https://github.com/informatics-isi-edu/chaise/issues/77)

Currently, we have an annotation for providing a prefered ordering of facets that should be displayed. This should be extended so that the default ordering is dependent on current facet set. Perhaps what we want is a simple filtering precondition the selects a ordering based on what filters are currently applied. The example presented from facebase is if you are looking for genes, then you shouldn't include somite count.

It could be argued that this might be better fixed by a proper model.....

### Long text field overflows box in card view
https://github.com/informatics-isi-edu/chaise/issues/160

### negation in faceting
(formerly https://github.com/informatics-isi-edu/chaise/issues/1356)

Allow for more complicated facet queries to be made by allowing users to search for something like "not column1 = value1".

### Facets should expand with more content
(formerly https://github.com/informatics-isi-edu/chaise/issues/1290)

When a facet is opened with 2 options, the height is fixed. When faceting criteria is removed, more options may be available but they won't show unless the facet is closed then opened again.

### have a distinct style for pre-selected filters
(formerly https://github.com/informatics-isi-edu/chaise/issues/1504)

# record app
### nested tables in record view are too small and not expandable
(formerly https://github.com/informatics-isi-edu/chaise/issues/81)

For instance,

http://vm-dev-030.misd.isi.edu/chaise/record/#1/legacy:mouse_age_stage/term=E13.5

The nested table seems to be one row in height. I think we want this to be

more than a single row height (2,3,4+?)
drag to expand

### Table size...
(formerly https://github.com/informatics-isi-edu/chaise/issues/90)

Can we indicate the number of rows and columns in the table in the details view somewhere. Its very hard to figure out what you have without this information.

### Big text fields in tables in details page
(formerly https://github.com/informatics-isi-edu/chaise/issues/91)

The table seems to be trying to include all of the text in a cell in the table representation. This makes the tables extremely hard to interprete. Could we set a maximum field length and perhaps use a ... or more type of thing...

### Error messages are too generic from record page
(formerly https://github.com/informatics-isi-edu/chaise/issues/138)

There are a variety of failure modes possible with the chaise/record page but the error messages tend to be too generic to communicate the real underlying errors.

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

### consolidate index.html
(formerly https://github.com/informatics-isi-edu/chaise/issues/266)

Reduce the number of duplications across *.index.html files by consolidating into a single index.html that handles the variances between each app in the makefile.

### reduce the number of assets
(formerly https://github.com/informatics-isi-edu/chaise/issues/1361)

limit the number of CSS and JS assets that are downloaded by the application
