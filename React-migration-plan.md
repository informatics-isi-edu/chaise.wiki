# Chaige migration plan


### Deriva web apps

- [ ] Extract the common config logic (getting the catalog, session, etc)
- [ ] Publish chaise so it can be used in other apps
- [ ] Create a skeleton of how to use the published chaise and document


### Chaise apps

#### General

- [x] config service
  - [x] catalog and static config
  - [x] configure ermrestjs
- [x] log service
- [ ] session service
  - [x] fetch session
  - [x] login
  - [x] logout
  - [ ] login2 popup for `termsAndConditionsConfig`
  - [ ] 401 handling
  - [ ] alert for session expired
  - [ ] validate session before mutation
  - [ ] lease optimization
- [ ] extract app skeleton
- [ ] tooltip
  - [ ] make sure all the elements have the same tooltip
  - [ ] add i icon for elements with tooltip
  - [ ] ellipsis logic for text that is partially displayed

#### Navbar

- [ ] HTML structure
  - [ ] proper scroll behavior
  - [ ] heuristics to open menu to right or left
  - [ ] styles/spacing
- [ ] bundle that can be used by static sites
  - [ ] test in static sites and document how it can be achieved
  - [ ] Come up with a plan about the clashing `custom.css` rules (new navbar vs old one)
  - [ ] minimal dependency set
- [x] menu
- [x] login menu
- [x] signup/login
- [x] go to rid
- [x] profile modal

#### RecordSet

- [ ] HTML structure
  - [x] layout
  - [x] proper scroll behavior
  - [ ] resizable side panel
- [ ] title bar
  - [x] title
  - [x] Permalink
  - [ ] saved query
    - [ ] dropdown
    - [ ] create new popup
    - [ ] show saved popup
  - [ ] export
    - [x] button
    - [ ] dropdown
    - [ ] loading indicator popup
    - [ ] make sure 401 handling is working (e.g. after login user should be able to continue)
- [x] search-box
  - [x] search input with proper tooltip
  - [x] automatic submit
  - [x] proper placeholder (ellipsis)
- [ ] Table header
  - [ ] display count
  - [ ] page size dropdown
  - [ ] create
  - [ ] edit
- [ ] flow-control
  - [x] main result
  - [x] aggregates
  - [ ] make sure it works properly in react state
  - [ ] facets
  - [ ] main count
- [ ] table
  - [x] column headers
    - [x] sort
  - [x] main content
  - [ ] ellipsis (`maxRecordsetRowHeight` support)
  - [ ] edit
  - [ ] delete
  - [x] pagination
- [ ] selected rows
  - [ ] proper wrapping behavior
  - [ ] clear selected row(s)
- [ ] selected facets
  - [ ] jump to facet
  - [ ] clear facet(s)
- [ ] faceting
  - [ ] HTML structure
    - [x] accordion panel
    - [ ] panel header
    - [ ] header and list must use ellipsis
  - [ ] choice picker
    - [ ] null/not-null
    - [ ] search
    - [ ] list
    - [ ] favorites support
    - [ ] popup
  - [ ] range picker
    - [ ] null/not-null
    - [ ] list
    - [ ] range inputs
    - [ ] histogram
  - [ ] check presence
- [ ] test cases

#### Record

- [ ] Skeleton of the app
- [ ] HTML structure
  - [ ] layout
  - [ ] main section
  - [ ] related section (accordions)
  - [ ] jump to section on load (based on query parameter)
  - [ ] Go to top button
  - [ ] "Loading..." text while related content requests are pending
- [ ] table of contents
  - [ ] layout (resizable)
  - [ ] jump to section
- [ ] title bar (title and crud buttons)
- [ ] export
- [ ] Share and cite popup
  - [ ] skeleton (hide/show version link, copy button, citation, warning logic)
  - [ ] support flow-control
- [ ] flow control
  - [ ] main
  - [ ] aggregates
  - [ ] related 
  - [ ] related aggregates
- [ ] related table content (recordset component)
  - [ ] layout in both inline and related
  - [ ] inline tooltip support
  - [ ] action column (edit, delete, unlink)
- [ ] related table header buttons
  - [ ] layout in both inline and related
  - [ ] Table Mode / Custom Mode
  - [ ] Explore
  - [ ] add related
    - communication with recordedit
    - update page after focus
  - [ ] link pure and binary
    - multi-select popup
    - disable rows
    - submit before close
  - [ ] unlink pure and binary
    - multi-select popup
    - handle errors, confirm delete
- [ ] test cases

#### RecordEdit

- [ ] Skeleton of the app
- [ ] HTML structure
  - [ ] layout
  - [ ] proper scroll behavior
  - [ ] handle multiple records
- [ ] title bar
  - [ ] layout
  - [ ] clone
- [ ] form
  - [ ] layout
  - [ ] input switch
    - [ ] text
    - [ ] disabled
    - [ ] number, float
    - [ ] boolean
    - [ ] longtext (markdown)
    - [ ] color
    - [ ] date, timestamp, timestamptz
    - [ ] foreign key
      - [ ] picker
      - [ ] default/preselected value
      - [ ] popup
    - [ ] asset
      - [ ] file picker
      - [ ] file uploader and upload progress popup
    - [ ] json
    - [ ] array
  - [ ] set all
- [ ] multi-edit/create resultset

#### Viewer

- ???