Changes to logging in branches (`ermrestjs:rid-loginfo` and `chaise:client-actions-w-source`):
  - added attributes `rid`, `source`, `main_rid`, `main_st`
  - added function `Tuple.defaultLogInfo` in ermrestJS


## Proposed modifications to logging info for nested content
Need to decide on a few different properties:
  - `schema_table` & `main_schema_table`
  - `rid` & `main_rid`

OR
  - `schema_table` & `leaf_schema_table`
  - `rid` & `leaf_rid`

Currently `schema_table` is always pertaining to the leaf whenever possible. `main_schema_table` would better ensure backwards compatibility. If using `main_schema_table`, then `main_rid` should be used as well.

Alternatively, it seems more logical that `schema_table` should always represent the same thing (main), and each subsequent request should have `leaf_schema_table` if it's acting on a table related to the main in some way.

NOTE: Before this decision can be made, if we have a table with multiple hops, should the main/leaf always be what's referenced or should it reference one level above/below all the time and not worry about the full path? Using something like `parent_schema_table` in combination with what `schema_table` is currently used for.

## Working through an example:
  - main -> leaf
    - `main_schema_table` (main) and `schema_table` (leaf)
    - `schema_table` (main) and `leaf_schema_table` (leaf)
  - main -> related -> leaf
    - Same 2 as above (only endpoints):
      - `main_schema_table` (leaf) and `schema_table` (leaf)
      - `schema_table` (main) and `leaf_schema_table` (leaf)
    - full logging
      - `main_schema_table` (leaf), `related_schema_table` (related), and `schema_table` (leaf)
      - `schema_table` (main), `related_schema_table`, and `leaf_schema_table` (leaf)
      - what if path includes another `related`?
    - partial logging of just parent relationship
      - `parent_schema_table` (related) and `schema_table` (leaf)
      - don't log `main` because it's logged in previous log requests

### What would this mean for facet "Show More" dialogs? 

Let's explore the case with the Foreign Key (FK) picker in `recordedit` in create mode. When interacting with the "Set All" button, the following is logged for the `Set All open` client action (from the FK to [add a Species](https://dev.rebuildingakidney.org/chaise/recordedit/#2/Gene_Expression:Specimen/)):
```
"action": "create/set-all/open",
"column": "Wx-LAae_hMB_HL-5HbUnXA", // random hash, maybe this should be constraint name for FK?
"catalog": "2",
"schema_table": "Vocabulary:Species", // leaf schema_table
"cid": "recordedit",
"pid": "1gcd2s0h22ua2elu1l4t29w4",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 5362
```

`source` will be added to this hash which will be the path to the FK. Based on the above, there are 3 scenarios for how to further define the log information for the action taken on a FK row in `recordedit`:
  - add `main_schema_table`
    - `main_schema_table` -> "Gene_Expression:Specimen"
    - `schema_table` -> leaf (unchanged)
  - add `leaf_schema_table`
    - change `schema_table` -> "Gene_Expression:Specimen"
    - `leaf_schema_table` -> "Vocabulary:Species"
  - add `parent_schema_table`
    - `parent_schema_table` -> "Gene_Expression:Specimen"
    - `schema_table` -> leaf (unchanged)


This is the current log info for the read server request when the FK picker is opened:
```
"catalog": "2",
"schema_table": "Vocabulary:Species",
"referrer": {
 "catalog": "2", 
 "schema_table": "Gene_Expression:Specimen"
},
"page_size": 25,
"cid": "recordedit",
"pid": "270u1y3r26ip2cvn2kfo1me6",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 3078
```

This has all of the information we care about already attached to the request (in the referrer). Should this request change to be consistent with the change we choose from above? Or should the above use referrer?

The following is the log info for an action taken inside that modal dialog:
```
"action": "fk/panel/show",
"catalog": "2",
"schema_table": "Vocabulary:Species",
"cid": "recordedit",
"pid": "270u1y3r26ip2cvn2kfo1me6",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 399236
```

### Because of the referrer, we know what the path was to load this modal, do we want to duplicate that information here?
  - Duplicate info
    - allows for stronger queries across `pid`s to verify interaction with this modal across many instances
    - no ordering of events and analysis needed to verify what the log describes
  - no duplication
    - cleaner log
    - less noise and easier to understand

If we duplicate, the addition would be one of the following, (the same is detailed above as well):
  - add `main_schema_table`
    - `main_schema_table` -> "Gene_Expression:Specimen"
    - `schema_table` -> leaf (unchanged)
  - add `leaf_schema_table`
    - change `schema_table` -> "Gene_Expression:Specimen"
    - `leaf_schema_table` -> "Vocabulary:Species"
  - add `parent_schema_table`
    - `parent_schema_table` -> "Gene_Expression:Specimen"
    - `schema_table` -> leaf (unchanged)


### Now we have to consider the next case of opening the Show More dialog. 
There are 2 Show More dialogs that can be opened from here, scalar and entity. We will look at scalar read first:
```
"catalog": "2",
"schema_table": "Vocabulary:Species",
"referrer": { 
 "catalog": "2", 
 "schema_table": "Vocabulary:Species"
},
"source": "ID",
"column": "ID",
"action": "recordset/viewmore",
"page_size": 25,
"cid": "recordedit",
"pid": "270u1y3r26ip2cvn2kfo1me6",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 1515936
```
This follows the 3rd scenario listed near the beginning, we log the "parent" or as it's called in the log, `referrer`. This could change to be like the following:
  - add `main_schema_table`
    - `main_schema_table` -> "Gene_Expression:Specimen"
    - `schema_table` -> leaf (unchanged)
  - add `leaf_schema_table`
    - change `schema_table` -> "Gene_Expression:Specimen"
    - `leaf_schema_table` -> "Vocabulary:Species"
  - add `parent_schema_table`
    - `parent_schema_table` -> "Vocabulary:Species" (same as referrer)
    - `schema_table` -> leaf (unchanged)
    - both `schema_table` values are the same (might be necessary to log this duplication for clarity)
  - add `related_schema_table` (and subsequently `main_schema_table` or `leaf_schema_table`)
    - with `main_schema_table`
      - `main_schema_table` -> "Gene_Expression:Specimen"
      - `related_schema_table` -> "Vocabulary:Species" (same as referrer) 
      - `schema_table` -> leaf (unchanged)
    - with `leaf_schema_table`
      - change `schema_table` -> "Gene_Expression:Specimen"
      - `related_schema_table` -> "Vocabulary:Species" (same as referrer)
      - `leaf_schema_table` -> "Vocabulary:Species"
    - This doesn't seem that bad in this case. Easier to see the picture as a whole


And entity read:
```
"catalog": "2",
"schema_table": "Antibody:Antibody_Tests",
"referrer": {
  "catalog": "2",
  "schema_table": "Vocabulary:Species"
},
"source": [
  { "inbound": ["Antibody","Antibody_Tests_Species_Tested_In_fkey"]},
 "RID"
],
"action": "recordset/viewmore",
"page_size": 25,
"cid": "recordedit",
"pid": "270u1y3r26ip2cvn2kfo1me6",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 785730
```

This also follows the 3rd scenario listed near the beginning, we log the "parent" or as it's called in the log, `referrer`. This could change to be like the following:
  - add `main_schema_table`
    - `main_schema_table` -> "Gene_Expression:Specimen"
    - `schema_table` -> leaf (unchanged)
  - add `leaf_schema_table`
    - change `schema_table` -> "Gene_Expression:Specimen"
    - `leaf_schema_table` -> "Antibody:Antibody_Tests"
  - add `parent_schema_table`
    - `parent_schema_table` -> "Vocabulary:Species" (same as referrer)
    - `schema_table` -> leaf (unchanged)
  - add `related_schema_table` (and subsequently `main_schema_table` or `leaf_schema_table`)
    - with `main_schema_table`
      - `main_schema_table` -> "Gene_Expression:Specimen"
      - `related_schema_table` -> "Vocabulary:Species" (same as referrer) 
      - `schema_table` -> leaf (unchanged)
    - with `leaf_schema_table`
      - change `schema_table` -> "Gene_Expression:Specimen"
      - `related_schema_table` -> "Vocabulary:Species" (same as referrer)
      - `leaf_schema_table` -> "Antibody:Antibody_Tests"
    - This seems like the worst case because then we have to worry about detailing every hop. This can get messy if it's more than just `main -> related -> leaf`


### And the last bit, when a client action is sent to the server from both scalar and entity "Show More" popups. 
To be consistent, scalar first:
```
"action": "fk/facet/page-size",
"catalog": "2",
"schema_table": "Vocabulary:Species",
"cid": "recordedit",
"pid": "270u1y3r26ip2cvn2kfo1me6",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 1817306
```
Paraphrasing the log object from the read call:
```
"referrer": { 
 "catalog": "2", 
 "schema_table": "Vocabulary:Species"
},
"source": "ID",
"column": "ID",
...
```

We can see in the client action request, a bunch of the information is now missing. All we have is the `schema_table` of the leaf table. This missing information can be gathered by looking backwards in the log, like was stated above. Do we want to force that or duplicate the content?

And the entity case:
```
"action": "fk/facet/page-size",
"catalog": "2",
"schema_table": "Antibody:Antibody_Tests",
"cid": "recordedit",
"pid": "270u1y3r26ip2cvn2kfo1me6",
"wid": "2hjz26k21z282bxp2j621vyu",
"elapsed_s": 2166526
```

We have the same as the scalar request above, a bunch of the information is missing. But we do have that in a previous request, do we duplicate again here or not?