[Parent page](https://dev.gudmap.org/chaise/recordset/#2/Common:Gene@sort(RID)) for all types of images.

# Prerequisites
Before testing the viewer, you might need to setup on the `rbk-dev` server the tests environment.

It consists of doing some database updates as well as some file modifications.

You can do them manually as described below by:
 - running some `SQL` commands
 - removing some lines from the `ImageProperties.xml` files.

Alternatively, you can doing automatically by running as user `root` the script located at https://github.com/informatics-isi-edu/rbk-project/blob/master/config-scripts/tests/viewer_tests_setenv.sh .

> Some images are not visible to anonymous users. Make sure you've logged in before running the test cases.

# Testing a branch
The URLs in the document are written based on the default location of chaise (`/chaise/`) and openseadragon-viewer (`/openseadragon-viewer/`). If you're testing a branch of Chaise or openseadragon-viewer (osd-viewer) that is not already merged with master, you MUST modify the listed URLs to ensure testing the correct versions. 

Based on the current implementation of Chaise and rbk/gudmap annotations, the osd-viewer iframe links are always pointing to `/chaise/`. So if you want to test a customized Chaise/osd-viewer location, you have to use the direct link to viewer app which can be found by clicking on the "full screen" link (or looking at the browser's Network tab.) To make the process of testing easier, wherever possible we've provided both record and viewer links.

# Test Cases

## Navbar
By default, Chaise will not display navbar for chaise apps that are included in an iframe. To override this behavior, `hideNavbar` query parameter can be used. For more information about this please refer to [Chaise documentation](https://github.com/informatics-isi-edu/chaise/blob/master/docs/user-docs/query-parameters.md#configurable-parameters-for-users). In the following tests, based on the existence of query parameter, make sure the navbar is properly displayed or is hidden.

## Zoom and pan
The app should support zoom in and out according to the button clicks and mouse clicks:
(a) Zoom in should happen on mouse right-click.
(b) Zoom out should happen on shift + mouse right-click.
(c) Zoom In/ Zoom out should happen on the respective toolbar buttons.

1. dzi
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org
2. iiif
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=18-642P
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=18-642P?waterMark=gudmap.org&meterScaleInPixels=4554686
3. jpg
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000


## Thumbnail

Thumbnail is a miniature of the image and it appears usually in the upper right corner for the dzi files.

4. jpg: should not be visible 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GN8?waterMark=rebuildingakidney.org&meterScaleInPixels=3624000

5. dzi: should be visible 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org

## Scale bar
If the scale information is available, the app should display the scale at the lower right corner. The scale should auto-adjust to different zoom levels. If there is no scale information, the app should show no scale on the image.

> The noted expected scale information is based on the completely zoomed-out image.

Here are the use cases of default and scale information from different sources:   

#### no scale information from xml metadata file or URL parameter (no scale bar shown) : 

6. dzi: 
   - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=14-47ZM?waterMark=gudmap.org

    Before testing, check that the following files don't have the `meterScaleInPixels=` line:
    ```
    /var/www/html/data/Gene_Expression/2018/4c5242902012928a469ef60c03f6170b/AF555/ImageProperties.xml
    /var/www/html/data/Gene_Expression/2018/4c5242902012928a469ef60c03f6170b/AF480/ImageProperties.xml
    /var/www/html/data/Gene_Expression/2018/4c5242902012928a469ef60c03f6170b/DAPI/ImageProperties.xml
    ```

7. iiif:
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-3RDT?waterMark=gudmap.org

8. jpg: 
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GN8?waterMark=rebuildingakidney.org

    Before testing, check the value of `Pixels_Per_Meter`:
    ```
    select "Pixels_Per_Meter" from "Gene_Expression"."Image" where "RID" = '16-2GN8';
    ```
    If it is not `null` (originally it is `3624000`), set it to `null`:
    ```
    update "Gene_Expression"."Image" set "Pixels_Per_Meter" = null where "RID" = '16-2GN8';
    update "Gene_Expression"."Image" set uri = '/openseadragon-viewer/mview.html? 
    url=/hatrac/resources/gene_expression/2017/RBKUSC20170405EXP27/RBKUSC20170405EXP27- 
    1.jpg&channelName=DAPI&aliasName=DAPI&url=/hatrac/resources/gene_expression/2017/RBKUSC20170405EXP27/RBKUSC20170405EXP27- 
    2.jpg&channelName=combo&aliasName=GATA3' where "RID" = '16-2GN8';
    ```

#### With the PixelPerMeters as a URL parameter. 

9. dzi: (no scale metadata in xml) (the scale bar will show `50 µm`)
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-47ZM
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-47ZM?waterMark=gudmap.org&meterScaleInPixels=70238000

    Before testing, check the value of `Pixels_Per_Meter`:
    ```
    select "Pixels_Per_Meter" from "Gene_Expression"."Image" where "RID" = '14-47ZM';
    ```
    If it is not `70238000` (originally it is `3511900`), set it to `70238000`:
    ```
    update "Gene_Expression"."Image" set "Pixels_Per_Meter" = 70238000 where "RID" = '14-47ZM';
    ```

10. iiif: (the scale bar will show `500 µm`)
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=18-642P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=18-642P?waterMark=gudmap.org&meterScaleInPixels=4554686

11. jpg: 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000


#### With PixelPerMeters metadata from the xml file generated from dzi processing (dzi only)

12. dzi: (the scale bar will show `2 mm`)
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org

#### With both PixelPerMeters as a URL parameter and metadata from xml (dzi only). 

This URL parameter overrides any other sources. Note: We should use a different value for the URL parameter e.g. use 100,000 instead of 1,000,000 so that the scale label on the scale is different. Need to modify the record for testing. In the `ImageProperties.xml` file the value is `3082824.615385` (on `rbk-www` it shows `1 mm`), but the `Pixels_Per_Meter` value in the database is `35119000`, so the scalebar will show `100 µm`.  

13. dzi: (the scale bar will show `100 µm`)
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-47ZA
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-47ZA?waterMark=gudmap.org&meterScaleInPixels=35119000

    Before testing, do the following update in the database:
    ```
    update "Gene_Expression"."Image" set "Pixels_Per_Meter" = 35119000 where "RID" = '14-47ZA';
    ```

## Screenshot
The app should allow taking a screenshot of the existing zoom and pan. Once engaged, users should be prompted to download an image file. What shown on the screen is what's seen on the image. 
  - The image file should contain attribution (e.g. www.gudmap.org) if exists at the lower left corner and a scale bar at the lower right corner. The attribution should locate within the actual image boundary instead of a fixed position on the canvas. 
  - The image file should contain the scale information (if applicable)
  - The image file should contain the visible annotations with correct positioning (if applicable)

When testing for screenshots, if you are using a 2nd screen (i.e. an external monitor) you should test this feature on both your primary screen and the 2nd screen. This is to make sure that the screenshot works with screens of different `pixelRatio`.

Here are different test cases:
#### with attribution---in the middle of the image: The screenshot is fully displayed and the attribution should be at the lower left corner. 

14. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org

15. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=18-642P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=18-642P?waterMark=gudmap.org&meterScaleInPixels=4554686

16. jpg: 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### with attribution---zoom all out and move the image to occupy the upper right quarter of the canvas: the position of the attribution should be with the image (toward the center area). 

17. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org

18. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=18-642P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=18-642P?waterMark=gudmap.org&meterScaleInPixels=4554686

19. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### without attribution: no text shown on the lower left corner. This case can not be tested from the `record` page as the attribution is provided by the `Consortium` column which has the constraint `not null`.
  - dzi: Use the viewer app link in 17 and remove the `waterMark` query parameter.
  - iiif: Use the viewer app link in 18 and remove the `waterMark` query parameter.
  - jpg: Use the viewer app link in 19 and remove the `waterMark` query parameter.

#### with scale bar---in the middle of the image: The screenshot is fully displayed and the scale should be at the lower right corner.

20. czi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org

21. iiif (annotations must be visible): 
    - record app: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-WWAP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-WWAP?waterMark=gudmap.org&meterScaleInPixels=4555361

22. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### with scale bar---zoom all out and move the image to occupy the upper left quarter of the canvas: the position of the scale should be with the image (toward the center area). 

23. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org

24. iiif:
    - record app: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-2H5C
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2H5C?waterMark=rebuildingakidney.org&meterScaleInPixels=3511900

25. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### without scale bar: no scale shown

26. dzi: 
    - record app: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-47YP
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=14-47YP?waterMark=gudmap.org

27. iiif:
    - record app: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=14-3RDT?waterMark=gudmap.org

28. jpg:
    - record app: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GN8?waterMark=rebuildingakidney.org


## Channels 
There should be a control to turn on and off different channels. By default, all channels are turned on (e.g. displaying the average pixel value). Users should be able to toggle on and off different channels. The contrast, gamma and brightness of the channel should update when changed.

29. czi : 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org
    - showing only `DAPI` channel, only blue is shown
    - showing only `Alexa Fluor 555` channel, only red is shown
    - showing both channels, a mixture of red and blue is shown

30. jpg :
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000
    - showing only `DAPI` channel, only blue is shown
    - showing only `PAX2` channel, only red is shown
    - showing both channels, a mixture of red and blue is shown

31. When there is no channel information, a default channel should be displayed:
    - record app: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=14-3RDT?waterMark=gudmap.org

## Annotations 

32. The annotation button should be disabled in the following cases:
    - The user doesn't have the required create ACL and the image doesn't have any annotations (find an image without any annotation and make sure you're not logged in.)

For the following test cases (image with annotations), use the following links: 
    - dzi
       - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
       - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0
    - jpg:
       - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
       - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG
  - iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=18-642P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=18-642P?waterMark=gudmap.org&meterScaleInPixels=4554686

#### Proper control from term UI (left pane) to images/links

33. Highlight button: clicking highlight should emphasize the corresponding overlay on the image. Clicking Un-highlight should de-emphasize the corresponding overlay. 
  - Under `all Display = None` situation, when users click the highlight button of an item, the annotation should be shown on the `openseadragon-viewer` and the item should be emphasized and the `eye` icon should not be crossed out

34. Show/Hide button: toggle to the show mode should show the overlay on the image. Toggle to the hide mode should hide the overlay on the image. 
- Under `all Display = All` situation, when users click the hide button of an item, the annotation should disappear on the `openseadragon-viewer` and the item should remain emphasized and the `eye` icon should be crossed out

35. The term ID should link to the corresponding Term record page. The title on the record page should have the same name as what's shown in the term UI. For example, clicking "ureteric trunk" should direct to this [URL](https://staging.gudmap.org/demo/chaise/record/#2/Vocabulary:Anatomy/RID=14-4ZN0)

#### Proper control from overlays to term UI (left pane)
36. Hover over the overlay should show tooltip
37. Clicking on the overlay should autoscroll and highlight the term UI element on the left 

#### Searchbox behaviour
38. Proper display of the search box. The version on staging has broken search button.

39. Clear term: Clicking an `x` should clear the term in the searchbox. 

40. Typing a keyword should only show term UI that contains the keyword 

#### Display all/none of annotations
41. Clicking display `All`, show all annotation overlays. The `eye` icon of each item on the list should all not to be crossed out.
42. Clicking display `None`, shows no overlay. The `eye` icon of each item on the list should all change to be crossed out.

#### thickness control 
43. changing the thickness control should change the thickness of the overlays in the image 
44. As the image is zoom-out (less detail), the thickness should automatically get thicker

#### Create annotation

45. Clicking on the new button in the annotation panel should open the create form. Users should be able to change annotation thickness in this mode too.
46. Submitting the form without adding the required fields should show a proper error message.
47. Users should not be able to choose anatomies that already have an annotation on the image.
48. The form should be displayed in "draw mode" and users should be able to switch to the other mode.
49. In "draw mode",
    - users should be able to draw a contour using free-form line, rectangle, and circle.
    - changing the color should change the color of all the drawings in this annotation.
    - users should be able to erase a drawing.
50. Submitting the form should show a "loading" message. After a successful action, the form should disappear and users should be able to see the newly created annotation in the form.

#### Edit annotation

51. Going to a page with svg annotations in the URL should not offer "edit" button. Use the following link to test this:
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/~vipul/chaise-demo/data/20160707-hKDCS19-133-JAM-0-30-00_scene3_fixed.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

52. Users should be able to click on "edit" on any of the annotations. The displayed edit form should be properly populated and users should be able to change annotation thickness in this mode too.
53. Submitting the form without adding the required fields should show a proper error message.
54. Users should not be able to choose anatomies that already have an annotation on the image.
55. The form should be displayed in "draw mode" and users should be able to switch to the other mode.
56. In "draw mode",
    - users should be able to draw a contour using free-form line, rectangle, and circle.
    - changing the color should change the color of all the drawings in this annotation.
    - users should be able to erase a drawing.
56. Submitting the form should show a "loading" message. After a successful action, the form should disappear and users should be able to see the updated annotation in the form.

#### delete annotation
57. Click on the "edit" button of any annotations.
58. "delete" button should be present at the bottom of the form and clicking on it should remove the annotation from the form.


#### SVG limitation handling

59. The svg should be displayed properly even if the style tag contains white spaces: 
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/styleWithSpace.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

60. The application should handle group level styling properly, i.e., style of parent should be cascaded to the child node: 
    - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/cascadingProperties.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

61. The application should properly assign an ID to each node while parsing the SVG. The cases include:
    - The node has an ID
    - The node has a name
    - The nodes parent has an ID
    - None of the above

    All these cases are implemented in one file: 

      - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/getNodeIdVariations.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

62. The application should work for the below mentioned variations of the viewBox of SVG:
    - The SVG has a viewBox with 4 values defining the position and dimension, in which case the SVG is displayed normally.
    - The viewBox has less than 4 values, in this case the SVG shouldn't be displayed:
      - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/threeViewboxAttributes.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org
    - The viewBox attribute is missing, but the file has an height and width, in this case the height and width is used to create a viewbox, and therefore the file is displayed: 
      - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/heightWidthNoViewbox.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org
    - This viewBox is missing and the file does not have a height and width either, then the SVG is not displayed and a console error is displayed: 
      - viewer app: https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/noViewbox.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org




