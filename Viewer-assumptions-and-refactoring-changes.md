In this document, we will summarize all the assumptions that the code is making. We will also mention the changes that we think we should make to the code. 

The openseadragon-orientated version of this doc can be found [here](https://github.com/informatics-isi-edu/openseadragon-viewer/wiki/Viewer-assumptions-and-refactoring-changes)

> This is written based on `annotation-drawing` in chaise (and `draw-annotation` in openseadragon-viewer.)

## Assumptions

### Old version

#### Image
- [ ] 1. There must an `id=<ID_VALUE>` filter in URL.
- [ ] 2. There must be an `id` column in the main table (we're not making any assumption about the table, but to make it easier in the rest of the document I will refer to this table as Image table).
- [ ] 3. There must be a `slide_id` column in the Image table. This is displayed on the page and also used for the screenshot file name.
- [ ] 4. There must be a `uri` column in the Image table. Although if `url` query parameters are passed into the viewer app, this column is not needed at all.

#### Annotation
- [ ] 1. `Gene_Expression:Image_annotation/Image=<ID_VALUE>` is available on the catalog. This is used for getting the list of annotations, as well as adding new annotations.
- [ ] 2. `File_URI` column in `Image_annotation` table (the asset column.)
- [ ] 3. We're not showing any pagination for annotations, so the request is getting `201` rows.
- [ ] 4. There must be an anatomy column on the annotation table. This is used in both chaise and osd-viewer.
- [ ] 5. The format of displaying annotations are hard-coded. It's supposed to show a list of row names. Currently, it's using anatomy name and id.
- [ ] 6. The annotation visible columns of the table are hard-coded in the code (to display the form for edit and create mode.)
- [ ] 7. The database columns of the table are hard-coded in the code (to send the request to ermrest.)
- [ ] 8. The request for finding existing annotation is completely hardcoded in the code (`Gene_Expression:Image_Annotation/Image=<ID_VALUE>&Anatomy=<ANATOMY_ID>`)


### New version

#### Image

- The main chaise URL returns a single row in a table that we are going to refer to as "Image". It must:
  - have a `RID` column which is displayed and used for fetching annotations.
  - have a `uri` column that stores the location of main image. If the stored value has query parameters, we will use the query parameter instead of the whole value (column name is configurable.)

#### Annotation
- There's an "Image annotation" table with the following structure (table name is configurable.):
  - a foreign key to the "Image" table (foreign key column name is configurable.)
  - an asset column (column name is configurable.)
  - "Z index" column that is used for generating the annotation filename. (column name is configurable.)
  - a foreign key to a vocabulary table ("annotated term") that is used to describe the annotation groups (column name and foreign key constraint are configurable.):
    - There's an `ID` column in the vocabulary table which is used for generating the group name and URL to vocabulary (column name is configurable).
    - There's a `Name` column in the vocabulary table which is used for generating the group name (column name is configurable.)
  - The combination of "Image" and the "annotated term" is unique.

## Issues

- [ ] Errors are not displayed. If the record doesn't exist, we're not giving any feedbacks and the page will just be blank.
- [x] The `Record Status` and `Curation Status` values are ignored while creating the annotation.
- [x] Changing the `Anatomy` value will create a new record in the `Image_annotation` table instead of updating the old one. This is because the existence check (to switch between edit and create) is done based on the combination of anatomy and Image value.
- [x] alerts are not using displayed properly.
- [x] Search box clear button is misplaced.
- [ ] In edit mode, if you change the anatomy or drawing, it will be reflected right away. Canceling edit is not reverting this.
   - We should show an error popup to warn the users with continue, save, reset options.
   - 
- [ ] Deleting an annotation that is stored in database and also is drawn from a file is not working properly.
- [ ] We should show an indicator that the page is waiting for annotations. If there is no annotation, we shouldn't show the left panel on load.
- [ ] Performance issue regarding annotations:
  - We're only reading 201 rows.
  - We might not be able to pass all the URLs in query parameters because of the length limitation.

## How it works

### Regarding the Image URL

The following is how we get the displayed image URL:

1. If query parameters are passed and there's at least a `url` value, only use whatever is defined in the query parameter.
2. Otherwise, if there's value in the `uri` column of the "Image" table, use it.
3. Otherwise, throw an error.




## Refactor

- [x] The main request (for Image table) is not using Reference API, while other requests are properly using Reference.
- [x] We should delay the whole page while loading like the rest of Chaise. Currently, on load, it's showing `No Slider ID`. And when it loads it is changing the value. Because of this, we're not giving any feedback that we're sending request and it's a bit confusing.
- [x] There used to be an `anatomy` table that had a direct relationship with the main table, but it's not used anymore.
- [ ] `annotation_comment` request is removed from the code. But its directives are still part of the code.
- [x] The left panel should be resizable the same as facet panel.
- [ ] The viewer has its own session service. Since it's not valid anymore, we should remove it.