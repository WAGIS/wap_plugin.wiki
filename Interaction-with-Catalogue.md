# Contents

* [Interaction with Catalogue](#interaction-with-catalogue)
    * [WaPOR Data Download](#wapor-data-download)
    * [Coordinate Selection](#coordinate-selection)
        * [Canvas Extent feature](#canvas-extent-feature)
        * [Get Edges feature](#get-edges-feature)
    * [Raster Download](#raster-download)
    * [Loading Raster](#loading-raster)

## Interaction with catalogue
The `WaPOR Catalog` feature creates the direct connection between the WaPOR portal and the QGIS software. After signing in, with the credentials of your WaPOR profile, the plugin gets updated and includes all the historical and near real-time data that the WaPOR portal offers.

### WaPOR Data Download
#### Step 1: Goto `WaPOR Catalog` tab and for `Workspace` param, choose `WAPOR_2`.
This step connects with the entire database of the WaPOR portal. Note that downloading data works only if the login is successful.

<img src="https://user-images.githubusercontent.com/30596797/155857949-2c1db06f-744a-4007-96f0-cc29a1aea050.png" width="360">

#### Step 2: Set `Level Filter` param to either level 1 (250m resolution), level 2 (100m resolution), or level 3 (30m resolution) based on the requirement

#### Step 3: The `Time Filter` param select the time frame of the dataset. They can either be (annual, monthly, dekadal, or daily).

#### Step 4: Select the `Country Filter` from the list.
The list will only have the countries/areas available for the selected data level. Note that for Level 1 and 2, the list has countries whereas for Level 3, the list has some areas of the African and Middle Eastern countries.

#### Step 5: Select the `Raster Type` from the list.
Again, note that the available datasets in the list strictly depends on the previous selections.

#### Step 6: Select `Measure`, `Time Interval`, and `Time Frame` from the available options in the list.

#### Step 7: Set the `Output path` using the file manager button.
It is recommended to store all the rasters in the same folder. If not, the indicator calculations might not find the required rasters.

#### Step 8: Indicate the `Name` as you prefer. 
Note that the plugin by default saves the data with a default suffix as
```
[Name]_[level]_[place]_[raster type][time filter].tif
```

<img src="https://user-images.githubusercontent.com/30596797/155857985-e06f2518-fa22-4e38-a020-de9b61de56d6.png" width="360">


When everything is ready, the next step is to select the study area as explained in the next section.


### Coordinate Selection
The study area selection can be done either using the `Canvas Extent` feature or using the `Get Edges` feature.

It is recommended to use a background layer. `Tip:` Download the `QuickMapServices` plugin from the 'Manage and Install Plugins'. The two background layer options stand out for locating places.
```
Web -> QuickMapServices -> Google -> Google Satellite
```
or
```
Web -> QuickMapServices -> OSM -> OSM Standart
```

<img src="https://user-images.githubusercontent.com/30596797/155858104-4ca12a57-4092-4126-a687-4110d8e0c075.png" width="720">

#### `Canvas Extent` feature
The `Canvas Extent` feature will take the current view in the QGIS canvas as shown in the example image below. If the selected dataset covers the entire canvas scope, its size will have the same extent as the canvas; else, it will download just the size that it has.

<img src="https://user-images.githubusercontent.com/30596797/155750635-d8677bdb-fabb-4e27-bd14-4cb19434fe9b.png" width="720">

<img src="https://user-images.githubusercontent.com/30596797/155750622-027100a2-bfa9-4287-adaf-cc58459b130f.png" width="720">


#### `Get Edges` feature
This feature will give you the freedom to create a polygon over the area of interest. After creating the polygon, you also have the option to save it. Hence, you will have the option to download more rasters for the saved polygon of the area of interest. 

Uncheck the `Use Canvas Extent` option and click on the `Get Edges` button. This will let you select multiple points on the map which together forms a region as shown in the figure below.

<img src="https://user-images.githubusercontent.com/30596797/155858246-96b2a4a6-b951-4ce2-a650-00c2c9ccb0b0.png" width="720">

Next, click on the `Save Polygon Co-ordinates` button. This will complete the polygon and prints some useful information on the plugin as shown in the figure below. Note that the polygon is also temporarily saved to use multiple times. You can use the `Reset Tool` button to select a different polygon.

<img src="https://user-images.githubusercontent.com/30596797/155858366-d81e1d74-d305-42e5-908f-8d9cb2364cb0.png" width="720">


### Raster Download
Click on the “Download” button and wait to be fully loaded (check the load bar at the bottom of the window). Depending on the size of the raster file, the download might take from a few seconds to several minutes. Make sure, you have a stable internet connection. Once the download is complete, the progress bar below indicates the completion.

### Loading Raster
This feature lets you load the raster into the canvas. The feature is straightforward. Goto to the file manager in the `Raster Load` window and select the `tif` file you are interested in and then click on the `Load in Canvas` button.

If you want to load another raster click on “Refresh” and select again the raster that you need.  


***
Goto [Top](#contents) or goto next page, [Indicator Calculator](https://github.com/WAGIS/wap_plugin/wiki/Indicator-Calculator)