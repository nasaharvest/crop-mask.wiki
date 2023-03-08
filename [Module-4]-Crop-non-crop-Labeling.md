## What are crop/non-crop labels?
Labeled images help train and validate the Street2Sat Machine Learning (ML) model that is used to create large datasets. The crowdsourcing process of labeling field-level images as either cropland and non-cropland provides needed data for the AI and ML models to produce accurate crop maps. 

## Why are crop/non-crop labels needed?
Many satellite-based analyses rely on ground-truth or photo-interpreted reference data for calibrating and evaluating models and map-based estimates. 

![reference label](https://user-images.githubusercontent.com/124819700/223751807-04b6f115-f3b5-4eea-af9d-99afaf24c0f5.png)


Once generated, an accurate crop mask can be used for a wide range of agriculture and food security analysis and decisions. For example estimating land use change and generating a crop type map.



## How are crop/non-crop labels generated?
### Getting Started
1. Go to [collect.earth](https://collect.earth/) in your browser (e.g., Google Chrome)
1. Click the Login/Register button in the upper right
1. Create an account or log in with an existing account
1. Send Ivan ([izvonkov@umd.edu](mailto:izvonkov@umd.edu)) the email you used for your account so you can be added to the NASA Harvest organization.
1. Navigate to the project link you have been given

Your screen should look similar to the image below.

![CEO Example](https://user-images.githubusercontent.com/124819700/223754203-147d8385-8e59-49a2-b410-15847346f8a0.png)

### Every time you open CEO to label 
To make sure you have the correct settings, go through the following steps each time you go to CEO to label points.
1. Under Imagery Options in the right panel, select **Sentinel-2** - this will be your default image source for labeling. Other sources (Planet Monthly Mosaics and Mapbox) will be used as needed.
1. Move the Year slider to the year of your project (e.g., for 2020 Ethiopia Tigray, move it to 2020). **This is important since the land cover may change from year to year!**
1. Move the month slider to a relevant month within the growing season for your project (e.g., for China, move it to something in the range June-October). 
1. Click the **Go to first plot** button

![CEO Example 2](https://user-images.githubusercontent.com/124819700/223755592-f203289a-be15-4fff-ba54-7e02d5deaffb.png)

### Labeling Points
When you first go to a point, the window will be zoomed to the bounds of a 1 km2 box around the point to label (yellow box). Your task is to label the **point**, not the bounding box. You may need to zoom out until you can see the relevant context for the point.

![CEO Example 3](https://user-images.githubusercontent.com/124819700/223854733-4aa2dca5-e04a-4c2b-8770-5ab429b917fb.png)

The default visualization selected for Sentinel-2 imagery is “Agriculture”, which is a combination of bands (SWIR, NIR, and blue) to emphasize crops. 
Growing/healthy crops will usually appear as bright green while fallow fields or bare soil will look brown/orange.

![CEO Example 4](https://user-images.githubusercontent.com/124819700/223855093-4b48e062-6b0b-4775-87ba-745f7cb44f00.png)

You can select other band combinations to visualize the Sentinel-2 imagery from the Band Combination drop-down. 
For example, True Color (red, green, blue) is shown here.

![CEO Example 5](https://user-images.githubusercontent.com/124819700/223855229-72f5359c-55b7-4ac7-9099-ebbd20dc99e5.png)

## Examples
### Cropland in Ethiopia
Crop calendars specify the months when crops are at key growth stages based on region and crop type.
The growing season for most crops in Ethiopia is around June to October. 

Planted fields should look green during these months with fields being cleared for planting/from harvesting in the months before/after.

![Ethiopia Crop Calendar](https://user-images.githubusercontent.com/124819700/223755397-88de3fcc-a8e5-488b-a03d-e00bda589caa.png)



### Cropland in Sudan
Crop calendars specify the months when crops are at key growth stages based on region and crop type.
The growing season for most crops in Ethiopia is around August to October. 
Planted fields should look green during these months with fields being cleared for planting/from harvesting in the months before/after.

![Sudan Crop Calendar](https://user-images.githubusercontent.com/124819700/223755321-46cfe901-9f2d-4cc7-9b60-426d56eb9bc9.png)



## Common issues
Here are some tips for troubleshooting if you run into issues with these instructions:
1. CEO recently added an Update Imagery button that you need to click whenever you change the Sentinel-2 year or month. Make sure you click this after you move the slider.
1. Sometimes Sentinel-2 will just show a white screen - this could mean it is taking a while to load or the scene is completely cloudy. Try choosing a different month or panning/zooming to trigger a re-load. You can also try switching to PlanetScope or Mapbox then switching back to Sentinel-2.


