# Manual Tests 

## Recordset with Faceting Functionality

### UI/UX Correctness
- Making sure facets open smoothly and border is highlighted when focused.
- clicking facet name in chiclets focuses facet.
- Spinners are showing/hiding properly.
- The height of facet should remain fixed upon changing the data.
- Left panel should be draggable (should adjust the width accordingly).
- pagination buttons should be visible.
- Selected are always visible in facet (not in show more)
- No value vs. empty in tables
- show more is showing the same list.

### Data Correctness
- The last facet that you have changed should not be updated.
- Verify that min/max are updated appropriately.
- Make sure create/download/permalink work with and without faceting.
- Make sure edit/delete work with and without faceting.
- Changing filter, should remove the pagination.
- Main Search: add search. change search. clear search. Search + facet.
- Facet search: 
  - add search, change another facet. Then go to show more.
  - search, select, change search and make sure that selected is shown.
- Range picker:
  - User should not be able to add duplicate filters.
  - User can submit just min or just max (should be in e2e).
  - Make sure integer/float/date/timestamp validators are working properly.
    - min and max values. validate the type. min should be less than max.
    - Removing the value, should remove the error message.
- Make sure count is updated.
- System columns:
  - RID is integer scalar (range)
  - RCB, RMB are text scalar (choice)
  - RCT, RMT are timestamp scalar (range)

### Flow Control


# Testing row level security

## Testing with one entity
Follow this [link](https://dev.gpcrconsortium.org/chaise/recordedit/#1/assets:cpm/id=30?invalidate=5841355026245247) and submit the page. You should not be able to change that entity. You should be presented with an error message saying: `Editing records for table: cpm is not allowed.`

## Testing with multiple entities.
Follow this [link](https://dev.gpcrconsortium.org/chaise/recordedit/#1/assets:cpm@sort(last_modified_timestamp::desc::,id)?limit=25) and submit the page. You should be able to change entities with Site name as USC. The 2 entities associated with iHuman shouldn't be editable. 

What should appear is a page of results with multiple tables. The first table should be those entities that have successfully been updated, whereas the second table presents the data that couldn't be updated. The first table should have entities with the `Site name` `USC`. The second table should have entities with the `Site name` `iHuman`.

