# Manual Tests 

## Recordset with Faceting Functionality

- Making sure facets open smoothly and border is highlighted when focused
- clicking facet name in chiclets focuses facet

# Testing row level security

## Testing with one entity
Follow this [link](https://dev.gpcrconsortium.org/chaise/recordedit/#1/assets:cpm/id=30?invalidate=5841355026245247) and submit the page. You should not be able to change that entity. You should be presented with an error message saying: `Editing records for table: cpm is not allowed.`

## Testing with multiple entities.
Follow this [link](https://dev.gpcrconsortium.org/chaise/recordedit/#1/assets:cpm@sort(last_modified_timestamp::desc::,id)?limit=25) and submit the page. You should be able to change entities with Site name as USC. The 2 entities associated with iHuman shouldn't be editable. 

What should appear is a page of results with multiple tables. The first table should be those entities that have successfully been updated, whereas the second table presents the data that couldn't be updated. The first table should have entities with the `Site name` `USC`. The second table should have entities with the `Site name` `iHuman`.

