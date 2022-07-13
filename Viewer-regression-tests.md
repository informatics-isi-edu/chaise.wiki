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
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org
2. iiif
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4554686
3. jpg
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000


## Thumbnail

Thumbnail is a miniature of the image and it appears usually in the upper right corner.

4. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org

5. iiif
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4554686

6. jpg: 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GN8?waterMark=rebuildingakidney.org&meterScaleInPixels=3624000

## Scale bar
If the scale information is available, the app should display the scale at the lower right corner. The scale should auto-adjust to different zoom levels. If there is no scale information, the app should show no scale on the image.

> The noted expected scale information is based on the completely zoomed-out image.

Here are the use cases of default and scale information from different sources:   

#### no scale information from xml metadata file or URL parameter (no scale bar shown) : 

7. dzi: (**THIS TEST NEEDS TO BE UPDATED** since the scale value exists in the database)
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-6F6J

    Before testing, check that the following files don't have the `meterScaleInPixels=` line:
    ```
    /var/www/html/data/Gene_Expression/2018/4c5242902012928a469ef60c03f6170b/AF555/ImageProperties.xml
    /var/www/html/data/Gene_Expression/2018/4c5242902012928a469ef60c03f6170b/AF480/ImageProperties.xml
    /var/www/html/data/Gene_Expression/2018/4c5242902012928a469ef60c03f6170b/DAPI/ImageProperties.xml
    ```

8. iiif:
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-3RDT?waterMark=gudmap.org

9. jpg: 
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

10. dzi: (no scale metadata in xml) (the scale bar will show `50 µm`)
    (**THIS TEST NEEDS TO BE UPDATED** since the scale value exists in the database so the query param value should be different)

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

11. iiif: (the scale bar will show `200 µm`)
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4555361

12. jpg (the scale bar will show `20 µm`): 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000


#### With PixelPerMeters metadata from the xml file generated from dzi processing (dzi only)

13. dzi: (the scale bar will show `2 mm`)
   - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
   - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org

#### With both PixelPerMeters as a URL parameter and metadata from xml (dzi only). 

This URL parameter overrides any other sources. Note: We should use a different value for the URL parameter e.g. use 100,000 instead of 1,000,000 so that the scale label on the scale is different. Need to modify the record for testing. In the `ImageProperties.xml` file the value is `3082824.615385` (on `rbk-www` it shows `1 mm`), but the `Pixels_Per_Meter` value in the database is `35119000`, so the scalebar will show `100 µm`.  

14. dzi: (the scale bar will show `100 µm`)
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
  - The image file should contain the channel names with correct colors (only in multi-channel images and if it's not hidden by user)

When testing for screenshots, if you are using a 2nd screen (i.e. an external monitor) you should test this feature on both your primary screen and the 2nd screen. This is to make sure that the screenshot works with screens of different `pixelRatio`.

Here are different test cases:
#### with attribution---in the middle of the image: The screenshot is fully displayed and the attribution should be at the lower left corner. 

15. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org

16. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4554686

17. jpg: 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### with attribution---zoom all out and move the image to occupy the upper right quarter of the canvas: the position of the attribution should be with the image (toward the center area). 

18. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org

19. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4554686

20. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### without attribution: no text shown on the lower left corner. This case can not be tested from the `record` page as the attribution is provided by the `Consortium` column which has the constraint `not null`.

21. dzi: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=null

22. iiif: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?meterScaleInPixels=4554686&waterMark=null

23. jpg: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?meterScaleInPixels=4158000&waterMark=null

#### with scale bar---in the middle of the image: The screenshot is fully displayed and the scale should be at the lower right corner.

24. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org

25. iiif (annotations must be visible): 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-WWAP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-WWAP?waterMark=gudmap.org&meterScaleInPixels=4555361

26. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### with scale bar---zoom all out and move the image to occupy the upper left quarter of the canvas: the position of the scale should be with the image (toward the center area). 

27. dzi:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org

28. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2H5C
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2H5C?waterMark=rebuildingakidney.org&meterScaleInPixels=3511900

29. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000

#### without scale bar: no scale shown

(**THIS TEST NEEDS TO BE UPDATED** since the scale value exists in the database)

30. dzi: 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-47YP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-47YP?waterMark=gudmap.org

31. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-3RDT?waterMark=gudmap.org

32. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GN8?waterMark=rebuildingakidney.org


## Channels 
- There should be a control to turn on and off different channels. 
- By default, all channels are turned on (e.g. displaying the average pixel value). 
- Users should be able to toggle on and off different channels. 
- The contrast, gamma and intensity range of the channel should update when changed.
- In multi-channel views the channel names should be visible by default and user should be able to toggle them.

33. dzi: 
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P?waterMark=gudmap.org
    - showing only `DAPI` channel, only blue is shown
    - showing only `Alexa Fluor 555` channel, only red is shown
    - showing both channels, a mixture of red and blue is shown

34. iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-47YP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-47YP?waterMark=gudmap.org&meterScaleInPixels=3082824
    - four channels should be displayed.

35. jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG?waterMark=rebuildingakidney.org&meterScaleInPixels=4158000
    - showing only `DAPI` channel, only blue is shown
    - showing only `PAX2` channel, only red is shown
    - showing both channels, a mixture of red and blue is shown

36. When there is no channel information, a default channel should be displayed:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-3RDT?waterMark=gudmap.org

## Annotations 

37. The annotation button should be disabled in the following cases:
    - The user doesn't have the required create ACL and the image doesn't have any annotations (find an image without any annotation and make sure you're not logged in.)

For the following test cases (image with annotations), use the following links: 
  
  - dzi
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=14-482P
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=14-482P
  - jpg:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GYG
  - iiif:
    - record app: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4554686

#### Proper control from term UI (left pane) to images/links

38. Highlight button: clicking highlight should emphasize the corresponding overlay on the image. Clicking Un-highlight should de-emphasize the corresponding overlay. 
  - Under `all Display = None` situation, when users click the highlight button of an item, the annotation should be shown on the `openseadragon-viewer` and the item should be emphasized and the `eye` icon should not be crossed out

39. Show/Hide button: toggle to the show mode should show the overlay on the image. Toggle to the hide mode should hide the overlay on the image. 
- Under `all Display = All` situation, when users click the hide button of an item, the annotation should disappear on the `openseadragon-viewer` and the item should remain emphasized and the `eye` icon should be crossed out

40. The term ID should link to the corresponding Term record page. The title on the record page should have the same name as what's shown in the term UI. For example, clicking "ureteric trunk" should direct to this [URL](https://staging.gudmap.org/demo/chaise/record/#2/Vocabulary:Anatomy/RID=14-4ZN0)

#### Proper control from overlays to term UI (left pane)
41. Hover over the overlay should show tooltip
42. Clicking on the overlay should autoscroll and highlight the term UI element on the left 

#### Searchbox behaviour
43. Proper display of the search box. The version on staging has broken search button.

44. Clear term: Clicking an `x` should clear the term in the searchbox. 

45. Typing a keyword should only show term UI that contains the keyword 

#### Display all/none of annotations
46. Clicking display `All`, show all annotation overlays. The `eye` icon of each item on the list should all not to be crossed out.
47. Clicking display `None`, shows no overlay. The `eye` icon of each item on the list should all change to be crossed out.

#### thickness control 
48. changing the thickness control should change the thickness of the overlays in the image 
49. As the image is zoom-out (less detail), the thickness should automatically get thicker

#### Create annotation

50. Clicking on the new button in the annotation panel should open the create form. Users should be able to change annotation thickness in this mode too.
51. Submitting the form without adding the required fields should show a proper error message.
52. Users should not be able to choose anatomies that already have an annotation on the image.
53. The form should be displayed in "draw mode" and users should be able to switch to the other mode.
54. In "draw mode",
    - users should be able to draw a contour using free-form line, rectangle, and circle.
    - changing the color should change the color of all the drawings in this annotation.
    - users should be able to erase a drawing.
55. Users should be able to click on "Back" button to undo all the changes.
56. Submitting the form should show a "loading" message. After a successful action, the form should disappear and users should be able to see the newly created annotation in the form.

#### Edit annotation

57. Going to a page with svg annotations in the URL should not offer "edit" button. Use the following link to test this:
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/~vipul/chaise-demo/data/20160707-hKDCS19-133-JAM-0-30-00_scene3_fixed.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

58. Users should be able to click on "edit" on any of the annotations. The displayed edit form should be properly populated and users should be able to change annotation thickness in this mode too.
59. Submitting the form without adding the required fields should show a proper error message.
60. Users should not be able to choose anatomies that already have an annotation on the image.
61. The form should be displayed in "draw mode" and users should be able to switch to the other mode.
62. In "draw mode",
    - users should be able to draw a contour using free-form line, rectangle, and circle.
    - changing the color should change the color of all the drawings in this annotation.
    - users should be able to erase a drawing.

63. Users should be able to click on "Back" button to undo all the changes.
  - Change the annotation color and ensure going "back" changes back to the original color.
  - Add new drawings and make sure the shapes are removed after going back.
  - Erase drawings and make sure the shapes are drawn again after going back.

64. Submitting the form should show a "loading" message. After a successful action, the form should disappear and users should be able to see the updated annotation in the form.

#### delete annotation
65. Click on the "edit" button of any annotations.
66. "delete" button should be present at the bottom of the form and clicking on it should remove the annotation from the form.


#### SVG limitation handling

67. The svg should be displayed properly even if the style tag contains white spaces: 
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/styleWithSpace.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

68. The application should handle group level styling properly, i.e., style of parent should be cascaded to the child node: 
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/cascadingProperties.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

69. The application should properly assign an ID to each node while parsing the SVG. The cases include:
    - The node has an ID
    - The node has a name
    - The nodes parent has an ID
    - None of the above

    All these cases are implemented in one file: 

      - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/getNodeIdVariations.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

70. The application should work for the below mentioned variations of the viewBox of SVG:
    - The SVG has a viewBox with 4 values defining the position and dimension, in which case the SVG is displayed normally.
    - The viewBox has less than 4 values, in this case the SVG shouldn't be displayed:
      - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/threeViewboxAttributes.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org
    - The viewBox attribute is missing, but the file has an height and width, in this case the height and width is used to create a viewbox, and therefore the file is displayed: 
      - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/heightWidthNoViewbox.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org
    - This viewBox is missing and the file does not have a height and width either, then the SVG is not displayed and a console error is displayed: 
      - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/openseadragon-viewer/test/svg/noViewbox.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org



## Multi-z support

71. Z-plane list should not be visible for images with single z-index:
  - https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP

For the following test cases (multi-z image), use the following link:
  - viewer app:  https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

72. Opening a viewer app for a multi-z image,
  - the z-index of main image must be visible (81).
  - number of available z-plane images must be visible (164).
  - only annotations of the image with z-index=81 must be visible.
  - should display as many images as it can fit based on the browser width.
  - proper thumbnail and z-index values must be visible for each image.
  - The thumbnail related to z-index 81 must be selected.
  - Previous and next buttons must be available.

### Changing main image

73. After Clicking on any z-plane in the z-plane list,
  - The selected z-plane thumbnail should be highlighted.
  - The displayed main image and z-index should change.
  - Annotations should be updated.
  - Channel settings should remain the same.
   - To test this, modify the channel settings, and then click on another image. Settings should remain the same.

### Z-plane list pagination

74. Users should be able to click on next button to see the next page of images.

75. Users should be able to click on previous button to see the previous page of images.

76. When the number of z planes retrieved from the server are less than the page size, all the z planes, in this case, should be left aligned in the z-plane container (Next button in this case must be disabled.) In all other cases (i.e. the number of z planes retrieved from the server are equal to the page size) they should be center aligned.

77. If the window size is increased, viewer app must fetch more z-planes and display them (images should be displayed with proper space between each other and from the other controls.)
  - current z plane = 1-10, current page size = 10;
  - new page size = 15 (page size increased), new fetched z planes = 11-15, => z planes shown = 1-15

78. If the window size decreases, the z-plane container should adjust without sending any request.
  - current z-plane = 1-10, current page size = 10;
  - new page size = 5 (page size decreased), => z planes shown = 1-5

### Jump to Z-index

79. Users should not be able to write anything other than 0-9 values in the search box.

80. Users should be able to select a z-index value and the list should be updated based on that.
  - Enter "12" in the input.
  - The input and button must become disabled. And the spinner should show up.
  - When the spinner disappears the list must be updated with the thumbnails before and after z-index 12 and z-index 12 should be selected.
  - Main image should be updated to z-index=12

> The search should start after clicking enter, pressing the button, or waiting few seconds. Make sure to test all these different ways.

81. Searching for a z-index that doesn't have enough values before or after should still highlight the correct z-index.

82. Upon searching for an out of range z-index, an error should show up.
  - Enter "400" (or any other values bigger than 164)
  - The input and button must become disabled. And the spinner should show up.
  - When the spinner disappears an error must show up.
  - Clicking on ok should dismiss the error and show the end of the list where the z-index=163 is selected.


### Update Default Z

83. The update button should only be visible after login.

84. Clicking on the button should update the default z index, and after update the button should become disabled.

85. When the current index is same as the default index, the update default button should be disabled.


### Z plane Slider

86. Sliding the thumb of the slider should show a tooltip above the thumb indicating the z index represented by that position.

87. Sliding and dropping the thumb to a new position should update the z plane list to show a new set of z indexes, centered around the slider value, and update the main image.

88. There numbers of the left and right side of the slider, representing the min and max range of the z indexes available, and hence the range of the slider.

89. Clicking on the previous and next button on either side of the slider, should change the z index to a previous and next value respectively, change the focus in the z plane list and change the image shown in the OSD.

90. If we are at the first index of the z plane list, clicking the previous button should change the content of the z plane list centered around the previous z index. Similarly, if we are at the last element of the list and we click the next button, the content of the z plane list should change, to be centered around the next value.

91. If we are the min (no values before it) or max (no values are it) z index, the previous and next button should be disabled.