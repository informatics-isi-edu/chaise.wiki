In this document, we will summarize all the assumptions that the code is making. We will also mention the changes that we think we should make to the code. 

The openseadragon-orientated version of this doc can be found [here](https://github.com/informatics-isi-edu/openseadragon-viewer/wiki/Viewer-assumptions-and-refactoring-changes)

> This is written based on `annotation-drawing` in chaise (and `draw-annotation` in openseadragon-viewer.)

## Assumptions

### Image
- [x] 1. There must an `id=<ID_VALUE>` filter in URL.
- [ ] 2. There must be an `id` column in the main table (we're not making any assumption about the table, but to make it easier in the rest of the document I will refer to this table as Image table).
- [ ] 3. There must be a `slide_id` column in the Image table. This is displayed on the page and also used for the screenshot file name.
- [ ] 4. There must be a `uri` column in the Image table. Although if `url` query parameters are passed into the viewer app, this column is not needed at all.

### Annotation
- [ ] 1. `Gene_Expression:Image_annotation/Image=<ID_VALUE>` is available on the catalog. This is used for getting the list of annotations, as well as adding new annotations.
- [ ] 2. `File_URI` column in `Image_annotation` table (the asset column.)
- [ ] 3. We're not showing any pagination for annotations, so the request is getting `201` rows.
- [ ] 4. There must be an anatomy column on the annotation table. This is used in both chaise and osd-viewer.
- [ ] 5. The format of displaying annotations are hard-coded. It's supposed to show a list of row names. Currently, it's using anatomy name and id.
- [ ] 6. The annotation visible columns of the table are hard-coded in the code (to display the form for edit and create mode.)
- [ ] 7. The database columns of the table are hard-coded in the code (to send the request to ermrest.)
- [ ] 8. The request for finding existing annotation is completely hard coded in the code (`Gene_Expression:Image_Annotation/Image=<ID_VALUE>&Anatomy=<ANATOMY_ID>`)

### OSD

- [ ] 1. The hatrac path of SVG annotations is hard-coded in the code.

## Issues

- [ ] Errors are not displayed. If the record doesn't exist, we're not giving any feedbacks and the page will just be blank.
- [ ] The `Record Status` and `Curation Status` values are ignored while creating the annotation.
- [ ] Changing the `Anatomy` value will create a new record in the `Image_annotation` table instead of updating the old one. This is because the existence check (to switch between edit and create) is done based on the combination of anatomy and Image value.
- [ ] alerts are not using displayed properly.
- [ ] Search box clear button is misplaced.

## Needs clarification

- If there's a `url` parameter in Chaise viewer, we're completely ignoring what's in the database. Is this intentional?

## Refactor

- [x] The main request (for Image table) is not using Reference API, while other requests are properly using Reference.
- [ ] We should delay the whole page while loading like the rest of Chaise. Currently, on load, it's showing `No Slider ID`. And when it loads it is changing the value. Because of this, we're not giving any feedback that we're sending request and it's a bit confusing.
- [x] There used to be an `anatomy` table that had a direct relationship with the main table, but it's not used anymore.
- [ ] `annotation_comment` request is removed from the code. But its directives are still part of the code.
- [ ] The left panel should be resizable the same as facet panel.
- [ ] The viewer has its own session service. Since it's not valid anymore, we should remove it.