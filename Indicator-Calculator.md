# Contents

* [Indicator Calculator](#indicator-calculator)
    * [Indicator Selection](#indicator-selection)
    * [Formula Parameters](#formula-parameters)
    * [Indicator Computation](#indicator-computation)

## Indicator Calculator
The indicators calculator feature brings together several indicators that can help the water accounting and productivity analysis of an agricultural area based on WaPOR Data. 

<img src="https://user-images.githubusercontent.com/30596797/155858676-881b8ef1-2f5c-4b65-b5ec-efe45ca9cc84.png" width="360">

### Indicator Selection
#### Step 1: Select one of the water accounting and productivity indicators from the list. At the moment, the following indicators are developed.

1. Equity
2. Beneficial Fraction
3. Adequacy 
4. Relative Water Deficit
5. Overall Consumption Ratio
6. Field Application Ration (efficiency)
7. Depleted Fraction

The plugin displays information such as formulas and a list of parameters required to compute the respective indicators.

<img src="https://user-images.githubusercontent.com/30596797/155859149-5bb4d2a4-ccb2-4299-9b3c-a947673f4b57.png" width="360">

### Formula Parameters

#### Step 2: Select the raster folder
The plugin automatically filters the available rasters. To do this, the `Raster Folder` has to be selected where all the rasters are present. Note that, if the indicator selected may require more than one raster as an input, those input rasters should all be located in the same folder.

The plugin only detects the rasters downloaded from the plugin. However, if you want to upload a raster for a parameter part of the indicator that you selected, the name of the raster should correspond as it is produced by the plugin with the “WaPOR Catalog” feature [here](https://github.com/WAGIS/wap_plugin/wiki/Interaction-with-Catalogue#step-8-indicate-the-name-as-you-prefer).

#### Step 3: Set the parameters
Select the rasters and set computation parameters if necessary. The plugin knows which parameters to expect for each indicator. Therefore, depending on the indicator and also the parameter that you are selecting, it will show you just the possible rasters to be selected. 

Other user inputs might be required for some of the indicators. Be aware that the value that you are adding is consistent with the units in WaPOR data. 

Likewise, for the indicators that need more than one raster, make sure that the rasters selected are consistent with each other for producing an accurate result. Make sure that the area, time series and time frame are the same for both rasters. 

### Indicator Computation
#### Step 4: Add an output file name and select the folder in which you want to save it. 
It is recommended to save the output indicator with the acronym or name of the indicator, the time frame and the area.

#### Step 5: Compute Indicator
Click on the `Calculate Indicator` button, and the plugin will calculate the indicator for you. If the button is disabled, the plugin does not have all the information or parameters to compute the respective indicator. 

<img src="https://user-images.githubusercontent.com/30596797/155859179-71e4c791-f84a-482e-9975-979d2ff87137.png" width="360">

There are two possible cases as a result. Some of the indicators have a `raster` as an output, and some have a `value`. For the `raster` as output, as soon as the plugin computes the indicator the raster automatically appears in the QGIS canvas as a new raster layer. On the other hand, for the value as output, the plugin will show the output in the interface of the plugin.


***
Goto [Top](#contents) or goto next page, [Tutorials](https://github.com/WAGIS/wap_plugin/wiki/Tutorials)