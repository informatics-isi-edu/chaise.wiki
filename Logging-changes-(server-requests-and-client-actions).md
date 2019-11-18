Need to decide on a few different properties:
  - `schema_table` & `main_schema_table`
  - `rid` & `main_rid`

OR
  - `schema_table` & `leaf_schema_table`
  - `rid` & `leaf_rid`

Currently `schema_table` is always pertaining to the leaf whenever possible. `main_schema_table` would better ensure backwards compatibility. If using `main_schema_table`, then `main_rid` should be used as well.

Alternatively, it seems more logical that `schema_table` should always represent the same thing (main), and each subsequent request should have `leaf_schema_table` if it's acting on a table related to the main in some way.

NOTE: Before this decision can be made, if we have a table with multiple hops, should the main/leaf always be what's referenced or should it reference one level above/below all the time and not worry about the full path.

A few examples:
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

What would this mean for facet "Show More" dialogs? Let's explore the case with the Foreign Key (FK) picker in `recordedit` in create mode. When interacting with the "Set All" button, the following is logged for that client action (from the FK to [add another Species](https://dev.rebuildingakidney.org/chaise/recordedit/#2/Gene_Expression:Specimen/):
```
"action": "create/set-all/open",
"column": "Wx-LAae_hMB_HL-5HbUnXA", // random hash 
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