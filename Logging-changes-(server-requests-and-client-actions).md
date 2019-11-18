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
