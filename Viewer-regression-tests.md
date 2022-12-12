# Viewer regression tests

Given the complexity of the viewer app, we're relying on manual testing to ensure all features are working correctly. This document will list all the features of the viewer app and how we should test them.


## Table of contents

* [Testing a branch](#testing-a-branch)
* [Images of interest](#images-of-interest)
* [Test cases](#test-cases)
    + [1. Navbar](#1-navbar)
    + [2. Zoom and pan](#2-zoom-and-pan)
    + [3. Thumbnail](#3-thumbnail)
    + [4. Scale bar](#4-scale-bar)
    + [5. Screenshot](#5-screenshot)
    * [6. Channels](#6-channels)
    * [7. Annotations](#7-annotations)
        + [7.1. Annotations in image panel](#71-annotations-in-image-panel)
        + [7.2. Side panel controls](#72-side-panel-controls)
        + [7.3. Line thickness](#73-line-thickness)
        + [7.4. Display all/none](#74-display-all-none)
        + [7.5. Search box](#75-search-box)
        + [7.6. Annotation list](#76-annotation-list)
        + [7.7. Create annotation](#77-create-annotation)
        + [7.8. Edit annotation](#78-edit-annotation)
        + [7.4. Delete annotation](#74-delete-annotation)
        + [7.5 SVG limtiation handling](#75-svg-limtiation-handling)
    * [8. Multi-z support](#8-multi-z-support)
        + [8.1. Multi-z vs. Single-z](#81-multi-z-vs-single-z)
        + [8.1. Changing displayed image](#81-changing-displayed-image)
        + [8.2. Update default z-index](#82-update-default-z-index)
        + [8.3. Jump to Z-index](#83-jump-to-z-index)
        + [8.4. Z-plane pagination](#84-z-plane-pagination)
        + [8.5. Z-plane slider](#85-z-plane-slider)

## Testing a branch
The URLs in the document are written based on the default location of chaise (`/chaise/`) and openseadragon-viewer (`/openseadragon-viewer/`). If you're testing a branch of Chaise or openseadragon-viewer (osd-viewer) that is not already merged with master, you MUST modify the listed URLs to ensure testing the correct versions. 

Based on the current implementation of Chaise and rbk/gudmap annotations, the osd-viewer iframe links are always pointing to `/chaise/`. So if you want to test a customized Chaise/osd-viewer location, you have to use the direct link to viewer app which can be found by clicking on the "full screen" link (or looking at the browser's Network tab.) To make the process of testing easier, wherever possible we've provided both record and viewer links.

## Images of interest

The following are images that can be used for testing different features:

### RID=16-ZHV8

- Record app: https://www.atlas-d2k.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHV8
- Viewer app: https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-ZHV8?waterMark=gudmap.org&meterScaleInPixels=4554686
- single-z, single channel
- has `Pixels_Per_Meter` value

### RID=16-2GQ8

- Record app: https://www.atlas-d2k.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GQ8
- single-z, single channel
- doesn't have `Pixels_Per_Meter` value

### RID=16-ZHTP

- Record app: https://www.atlas-d2k.org/chaise/record/#2/Gene_Expression:Image/RID=16-ZHTP
- single-z, single channel
- has user-generated annotation
- has `Pixels_Per_Meter` value

### RID=14-47YP

- Record app: https://www.atlas-d2k.org/chaise/record/#2/Gene_Expression:Image/RID=14-47YP
- Viewer app: https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=14-47YP?waterMark=gudmap.org&meterScaleInPixels=3082824
- single-z, multi channel
- has `Pixels_Per_Meter` value

### RID=17-H2AR

- Record app: https://www.atlas-d2k.org/chaise/record/#2/Gene_Expression:Image/RID=17-H2AR
- multi-z, single channel
- doesn't have `Pixels_Per_Meter` value


### RID=16-2GGW
- Record app: https://www.atlas-d2k.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GGW
- multi-z, multi channel
- has `Pixels_Per_Meter` value




## Test cases

In this section we will list all the features of viewer app. For general features, you can test using any of the images from the [images of interest][#images-of-interest] list. For more specific tests, the image of interest will be noted.


### 1. Navbar

By default, Chaise will not display navbar for chaise apps that are included in an iframe. To override this behavior, `hideNavbar` query parameter can be used. For more information about this please refer to [Chaise documentation](https://github.com/informatics-isi-edu/chaise/blob/master/docs/user-docs/query-parameters.md#configurable-parameters-for-users). In the following tests, based on the existence of query parameter, make sure the navbar is properly displayed or is hidden.

### 2. Zoom and pan

The app should support zoom in and out according to the button clicks and mouse clicks:

1. Clicking on "Zoom in" button should zoom the image. It should not do anything if user is all the way zoomed in.
3. Clicking on "Zoom out" button should zoom the image. It should not do anything if user is all the way zoomed out.
5. Clicking on "Reset zoom" button should change the zoom level to what it was on load.
6. Zoom in should happen on mouse right-click.
7. Zoom out should happen on shift + mouse right-click.
8. User should be able to zoom in and zoom out using mouse wheel. 

### 3. Thumbnail

Thumbnail is a miniature of the image and it appears usually in the upper right corner.

1. Thumbnail should appear while user is interacting with the image.
2. Thumbnail should display where user has zoomed in the image.


### 4. Scale bar

If the scale information is available, the app should display the scale at the lower right corner. The scale should auto-adjust to different zoom levels. If there is no scale information, the app should show no scale on the image.

The scale information is tied to the zoom level, and the displayed scale will change during zoom. The noted expected scale information below is based on the completely zoomed-out image.

1. The viewer app should show the scalebar based on the value in the database.
    - Viewer app: https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-ZHV8
    - Expected value on load: 500 µm
    - Expected value when zoomed all the way out: 500µm
    - Expected value when zoomed all the way in: 20µm

2. The viewer app should not show any scalebars if its value is not captured in database.
    - Viewer app: https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-2GQ8

3. We should be able to hide the scalebar by passing empty `meterScaleInPixels` query parameter.
    - Viewer app: https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-ZHV8?meterScaleInPixels=

4. We should be able to change scalebar value by passing `meterScaleInPixels` query parameter.
    - Viewer app link 1 (override DB value): https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-ZHV8?meterScaleInPixels=2000
        - Expected value on load / zoomed all the way out: 1m
        - Expected value when zoomed all the way in: 50mm
    - Vieewr app link 2: https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-2GQ8?meterScaleInPixels=2000
        - Expected value: 50mm


### 5. Screenshot

The app should allow taking a screenshot of the existing zoom and pan. Once engaged, users should be prompted to download an image file. What shown on the screen is what's seen on the image. 
  - The image file should contain watermark (e.g. www.gudmap.org) if exists at the lower left corner. The watermark should locate within the actual image boundary instead of a fixed position on the canvas. 
  - The image file should contain the scale information at the lower right corner (if applicable).
  - The image file should contain the visible annotations with correct positioning (if applicable).
  - The image file should contain the channel names with correct colors (only in multi-channel images and if it's not hidden by user)

When testing for screenshots, if you are using a 2nd screen (i.e. an external monitor) you should test this feature on both your primary screen and the 2nd screen. This is to make sure that the screenshot works with screens of different `pixelRatio`.

The following are different cases that you should test. Move the image around and make sure watermark and scale are in the proper position.

1. [Single channel image](#RID16-ZHV8)
  a. Try with or without channel names.
  b. Zoom to somewhere with and without annotation.
  c. Change color configuration and try again.

2. [Single channel image without watermark](https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-ZHV8?waterMark=)
  a. Try with or without channel names.
  b. Zoom to somewhere with and without annotation.
  c. Change color configuration and try again.

3. [Single channel image without scalebar](https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=16-ZHV8?meterScaleInPixels=)
  a. Try with or without channel names.
  b. Zoom to somewhere with and without annotation.
  c. Change color configuration and try again.

4. [Multi channel image](#RID14-47YP)
  a. Try with or without channel names.
  b. Zoom to somewhere with and without annotation.
  c. Toggle some channels and try again.
  d. Change color configuration and try again.

2. [Multi channel image without watermark](https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=14-47YP?waterMark=)
  a. Try with or without channel names.
  b. Zoom to somewhere with and without annotation.
  c. Toggle some channels and try again.
  d. Change color configuration and try again.

3. [Multi channel image without scalebar](https://www.atlas-d2k.org/chaise/viewer/#2/Gene_Expression:Image/RID=14-47YP?meterScaleInPixels=)
  a. Try with or without channel names.
  b. Zoom to somewhere with and without annotation.
  c. Toggle some channels and try again.
  d. Change color configuration and try again.


## 6. Channels


The images in the viewer app are typically displayed by showing layers on top of each other. Each layer is called a "channel". Each channel is labeled in the database by a name.

### 1. Single-channel image

Use the [#RID=16-ZHV8](#RID16-ZHV8) image for these test cases.

1. The channel panel and name overlay should be hidden on load.
2. Clicking on "Show channel list" should display the channel panel, with one channel named "TL Brightfield".
3. "Intensity range" and "Gama" should be visible.
4. Given that this channel is not "greyscale", Hue control should be hidden.
5. "Collapse all" and "Expand all" should work.
6. "Display all" and "Hide all" should work.
7. Clicking on the hamburger menu should display "Show channel Names".
  a. Clicking this option should show the channel name on top of the image and change the label to "Hide channel names".
8. Intensity range,
  a. Min and max sliders should work and change the displayed image.
  b. The user should be able to set the min and man values directly.
9. Gamma,
  a. The user should be able to use the slider to see the effects of different Gamma values.
10. Clicking on "reset settings" should reset the color configuration to the original state on load.
11. Clicking on "save" should save the new configuration. 
  a. Clicking on "reset settings" after saving should revert only to the saved state (not the load state). 
12. Anonymous users (or users without proper ACLs) should not see the "save" buttons.
### 2. Multi-channel image

Use the [#RID=16-ZHV8](#RID14-47YP) image for these test cases. 

> Make sure to revert the color configuration to its original values after doing the tests.

1. The channel panel and name overlay should be visible on load.
2. Clicking on "Show/Hide channel list" should toggle the channel panel.
3. In this particular image,
  a. Four channels should be visible: 
  b. DAPI with Hue=240
  c. Alexa Fluor 488 with Hue=132 
  d. Alexa Fluor 55 with Hue=0
  e. Alexa Fluor 647 with Hue=60
  f. Default gamma values should be 0.55 
4. "Collapse all" and "Expand all" should work.
5. "Display all" and "Hide all" should work.
6. Clicking on the hamburger menu should display "Hide channel Names".
  a. Clicking this option should hide the channel name on top of the image and change the label to "Show channel names".
7. Users should be able to toggle each channel.
8. For each channel,
  a. Make sure intensity range inputs and slider work properly.
  b. Make sure the Gamma input and slider work properly.
  c. Make sure the Saturation input and slider work properly.
  d. Make sure the Hue input and slider work properly.
  e. Clicking on "greyscale" should show the original greyscale image without applying any hue/color.
  f. Make sure save and revert buttons work.
9. Anonymous users (or users without proper ACLs) should not see the "save" buttons.



## 7. Annotations

The viewer app allows users to draw annotations on the image. This allows them to highlight the areas of interest. Each annotation is usually associated with a "vocabulary term". The "vocabulary term" is used to ensure the uniqueness of annotations and will be displayed in the side panel list.


### 7.1. Annotations in image panel

1. Annotations should be displayed in the proper position.
1. Hovering over an annotation in the image panel should show a tooltip.
2. Clickin on an annotation in the image panel should highlight it in the list.

### 7.2. Side panel controls

1. By default, side panel should be hidden for images without any annotations.
2. By default, side panel should be open for images with annotation.
3. Clicking on "Show/Hide annotations" button should toggle the side panel.

### 7.3. Line thickness

1. User should be able to drag the line thickness around. This should change the thickness of displayed annotations.
2. Users should be able to click anywhere on the line thickness slider to directly change the value.
3. Changing the zoom level should change the default line thickness value.

### 7.4. Display all/none

1. Clicking display `All`, show all annotation overlays. The `eye` icon of each item on the list should all not to be crossed out.
2. Clicking display `None`, shows no overlay. The `eye` icon of each item on the list should all change to be crossed out.

### 7.5. Search box

1. The annotation list should filter as soon as uesr starts typing.
2. THe "x" should clear the search term.

### 7.6. Annotation list

1. The annotations should properly be listed. Each annotation should have,
  - A colored square noting its color.
  - The annotated term `Name`.
  - Annotated term `ID` that links to `Image_Annotation` record (should open in new tab).
  - Appropriate controls.
2. Clicking on the row should highlight hte annotation. Clicking again should reverse this action.
3. User should be able to hide/show annotation by clicking on "eye" icon.
4. Clicking on "share" button should open the share popup.
5. Depending user's ACL edit and delete buttons should be visible for annotations.


### 7.7. Create annotation

1. Anonymous users (or users without proper permisison), should not see the "create annotation" button.
2. Clicking on the new button in the annotation panel should open the create form. Users should be able to change annotation thickness in this mode too.
3. Submitting the form without adding the required fields should show a proper error message.
4. Users should not be able to choose anatomies that already have an annotation on the image.
5. The form should be displayed in "draw mode" and users should be able to switch to the other mode.
6. In "draw mode",
    - users should be able to draw a contour using free-form line, rectangle, and circle.
    - changing the color should change the color of all the drawings in this annotation.
    - users should be able to erase a drawing.
7. Users should be able to click on "Back" button to undo all the changes.
8. Submitting the form should show a "loading" message. After a successful action, the form should disappear and users should be able to see the newly created annotation in the form.

### 7.8. Edit annotation

1. Going to a page with svg annotations in the URL should not offer "edit" button. Use the following link to test this:
    - viewer app: https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2EC6?url=/iiif/2/https%3A%2F%2Fderiva-imaging.isi.edu%2Fimages%2F20160707-hKDCS19_133-JAM-0-30-000-3.tif/info.json&url=/~vipul/chaise-demo/data/20160707-hKDCS19-133-JAM-0-30-00_scene3_fixed.svg&channelName=TL%20Brightfield&meterScaleInPixels=455504&waterMark=GUDMAP.org

2. Users should be able to click on "edit" on any of the annotations. The displayed edit form should be properly populated and users should be able to change annotation thickness in this mode too.
3. Submitting the form without adding the required fields should show a proper error message.
4. Users should not be able to choose anatomies that already have an annotation on the image.
5. The form should be displayed in "draw mode" and users should be able to switch to the other mode.
6. In "draw mode",
    - users should be able to draw a contour using free-form line, rectangle, and circle.
    - changing the color should change the color of all the drawings in this annotation.
    - users should be able to erase a drawing.

7. Users should be able to click on "Back" button to undo all the changes.
  - Change the annotation color and ensure going "back" changes back to the original color.
  - Add new drawings and make sure the shapes are removed after going back.
  - Erase drawings and make sure the shapes are drawn again after going back.

8. Submitting the form should show a "loading" message. After a successful action, the form should disappear and users should be able to see the updated annotation in the form.

### 7.4. Delete annotation

1. Clicking on the "delete" button in annotation list should remove the annotation.
2. "delete" button should also be visible in the edit form.

### 7.5 SVG limtiation handling

TODO

## 8. Multi-z support

When users open a multi-z image, the viewer app's default display will change a bit. Viewer app will display the list of available images so users can browser between different z-indexes.

### 8.1. Multi-z vs. Single-z

1. Z-plane list should not be visible for images with single z-index.

2. After opening a viewer app for [a multi-z image](#images-of-interest),

  - the z-index of main image must be visible.
  - number of available z-plane images must be visible.
  - only annotations of the displayed image (not other z-index images) must be visible.
  - should display as many images as it can fit based on the browser width.
  - proper thumbnail and z-index values must be visible for each image.
  - The thumbnail related to displayed image must be selected.
  - Previous and next buttons must be available.


### 8.1. Changing displayed image

1. After Clicking on any z-plane in the z-plane list,
  - The selected z-plane thumbnail should be highlighted.
  - The displayed main image and z-index should change.
  - Annotations should be updated.
  - Channel settings should remain the same.
   - To test this, modify the channel settings, and then click on another image. Settings should remain the same.

### 8.2. Update default z-index


1. The update button should only be visible after login.

2. Clicking on the button should update the default z index, and after update the button should become disabled.

3. When the current index is same as the default index, the update default button should be disabled.

### 8.3. Jump to Z-index

1. Users should not be able to write anything other than 0-9 values in the search box.

2. Users should be able to select a z-index value and the list should be updated based on that.
  - Enter "12" in the input.
  - The input and button must become disabled. And the spinner should show up.
  - When the spinner disappears the list must be updated with the thumbnails before and after z-index 12 and z-index 12 should be selected.
  - Main image should be updated to z-index=12

> The search should start after clicking enter, pressing the button, or waiting few seconds. Make sure to test all these different ways.

3. Searching for a z-index that doesn't have enough values before or after should still highlight the correct z-index.

4. Upon searching for an out of range z-index, an error should show up.
  - Enter "400" (or any other values bigger than the allowed number of z-index for the image)
  - The input and button must become disabled. And the spinner should show up.
  - When the spinner disappears an error must show up.
  - Clicking on ok should dismiss the error and show the end of the list where the highest z-index is selected.

### 8.4. Z-plane pagination

1. Users should be able to click on next button to see the next page of images.

2. Users should be able to click on previous button to see the previous page of images.

3. When the number of z planes retrieved from the server are less than the page size, all the z planes, in this case, should be left aligned in the z-plane container (Next button in this case must be disabled.) In all other cases (i.e. the number of z planes retrieved from the server are equal to the page size) they should be center aligned.

4. If the window size is increased, viewer app must fetch more z-planes and display them (images should be displayed with proper space between each other and from the other controls.)
  - current z plane = 1-10, current page size = 10;
  - new page size = 15 (page size increased), new fetched z planes = 11-15, => z planes shown = 1-15

5. If the window size decreases, the z-plane container should adjust without sending any request.
  - current z-plane = 1-10, current page size = 10;
  - new page size = 5 (page size decreased), => z planes shown = 1-5

### 8.5. Z-plane slider


1. Sliding the thumb of the slider should show a tooltip above the thumb indicating the z index represented by that position.

2. Sliding and dropping the thumb to a new position should update the z plane list to show a new set of z indexes, centered around the slider value, and update the main image.

3. There numbers of the left and right side of the slider, representing the min and max range of the z indexes available, and hence the range of the slider.

4. Clicking on the previous and next button on either side of the slider, should change the z index to a previous and next value respectively, change the focus in the z plane list and change the image shown in the OSD.

5. If we are at the first index of the z plane list, clicking the previous button should change the content of the z plane list centered around the previous z index. Similarly, if we are at the last element of the list and we click the next button, the content of the z plane list should change, to be centered around the next value.

6. If we are the min (no values before it) or max (no values are it) z index, the previous and next button should be disabled.