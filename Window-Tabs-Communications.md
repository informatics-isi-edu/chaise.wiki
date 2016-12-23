# Communication Between Parent and Child Tabs

## Use Case
We want to open the RecordEdit in a new tab from different apps to add new records or edit existing records of some table. We may want to pass the prefill data to the RecordEdit app. Upon submission of the changes, we want to see our originating app/tab updated with the new or modified records without refreshing the whole page. We want to avoid using cookies (sent from/to the server with each http response/request) or local storage (no expiration date and requires clean up).

## Concept
Parent tab defines function calls on its window object, which are used by the child tab to communicate with. The child tab first calls `window.opener` to get a handle of the parent's window object.

## Workflow
1. parent defines entry points which consult local hashmaps etc.
   * `window.getPrefill(url)` function
   * `window.childChanged(url, ...)` function
2. parent sets up hashmap contents using child url as key
3. parent launches child (and captures window object to variable)
4. child starts to run
5. child does conditional prefill startup
   * have `window.opener`, or skip prefill
   * have `window.opener.getPrefill`, or skip prefill
   * `prefill = window.opener.getPrefill(child_location)`
   * `prefill != null`, or skip prefill
6. child does remaining app logic
7. child does submit/data change
8. child does conditional signalling after server update success
   * have `window.opener`, or skip signal
   * have `window.opener.childChanged`, or skip signal
   * `window.opener.childChanged(child_location, ...)`
9. parent can poll (or listen?) for child window close status
   if needed

