[Parent page](https://dev.gudmap.org/chaise/recordset/#2/Common:Gene@sort(RID)) for all types of images.
#### Zoom and Pan
The app should support zoom in and out according to the button clicks and mouse clicks.

It should support the following file formats: 
- czi (https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0)
- tiff from image server (https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT)
- jpg (https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG)
- tiff 

Thumbnail should be visible based on file type:
- jpg 
(https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GN8?waterMark=rebuildingakidney.org&meterScaleInPixels=3624000)
- czi
(https://dev.gudmap.org/~vipul/chaise/viewer/#2/Gene_Expression:Image/id=16-2GM0?waterMark=gudmap.org)
#### Scale bar
If the scale information is available, the app should display the scale at the lower right corner. The scale should auto-adjust to different zoom level. If there is no scale information, the app should show no scale on the image.

Here are the use cases of default and scale information from different sources:   
- no scale information (no scale bar shown) : 
  - czi (remove scale metadata from xml): https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-47YP 
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
  - jpg: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
  - tiff 
- With the PixelPerMeters as a URL parameter. 
  - czi: (no scale metadata in xml) https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-47ZM (the scale bar will show `50 µm`)
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-2H5C (the scale bar will show `50 µm`)
  - jpg: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
  - tiff
- With PixelPerMeters metadata from the xml file generated from czi processing (czi only)
  - czi: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0 (the scale bar will show `2 mm`)
- With both PixelPerMeters as a URL parameter and metadata from xml (czi only). This URL parameter overrides any other sources. Note: We should use a different value for the URL parameter e.g. use 100,000 instead of 1,000,000 so that the scale label on the scale is different. Need to modify the record for testing.  
  - czi: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-47ZA (the scale bar will show `50 µm`)

#### Screenshots
The app should allow taking a screenshot of the existing zoom and pan. Once engaged, users should be prompted to download an image file. What shown on the screen is what's seen on the image. The image file should contain attribution (e.g. www.gudmap.org) if exists at the lower left corner and a scale bar at the lower right corner. The attribution should locate within the actual image boundary instead of a fixed position on the canvas. 

Here are different test cases:
- with attribution---in the middle of the image: The screenshot is fully displayed and the attribution should be at the lower left corner. 
  - czi: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
  - jpg: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
  - tiff
- with attribution---zoom all out and move the image to occupy the upper right quarter of the canvas: the position of the attribution should be with the image (toward the center area). 
  - czi: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
  - jpg: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
  - tiff
- **without attribution**: no text shown on the lower left corner. This case can not be tested from the `record` page as the attribution is provided by the `Consortium` column which has the constraint `not null`.
  - czi: 
  - tiff from image server: 
  - jpg: 
  - tiff
- with scale bar---in the middle of the image: The screenshot is fully displayed and the scale should be at the lower right corner.
  - czi: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
  - jpg: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
  - tiff
- with scale bar---zoom all out and move the image to occupy the upper left quarter of the canvas: the position of the scale should be with the image (toward the center area). 
  - czi: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
  - jpg: https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG
  - tiff
- without scale bar: no scale shown
  - czi: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-47YP
  - tiff from image server: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=14-3RDT
  - jpg: https://dev.rebuildingakidney.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GN8
  - tiff

#### Multi-channels  
There should be a control to turn on and off different channels. By default, all channels are turned on (e.g. displaying the average pixel value). Users should be able to toggle on and off different channels. The contrast, gamma and brightness of the channel should update when changed.

- czi : [dev](https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0), [production--proper display](https://www.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GM0) --- vipul/serban please fill in the proper detail of the channels.
  - showing only `DAPI` channel, only blue is shown
  - showing only `Alexa Fluor 555` channel, only red is shown
  - showing both channels, a mixture of red and blue is shown
- jpg : [dev](https://dev.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG), [production--proper display](https://www.gudmap.org/chaise/record/#2/Gene_Expression:Image/RID=16-2GYG) --- vipul/serban please fill in the proper detail of the channels.
  - showing only `DAPI` channel, only blue is shown
  - showing only `PAX2` channel, only red is shown
  - showing both channels, a mixture of red and blue is shown
- tiff from image server: N/A 

#### Annotations 
- 



