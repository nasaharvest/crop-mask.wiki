## Introduction to Corrective Labeling
Once the crop mask for the region of interest meets the metric condition [F-1 score> 0.7], it qualifies as a good map. However, if the metric falls below 0.7, then more data must be added to increase the training samples hence improving the model's performance. This process of choosing informative samples which a user subsequently annotates and incorporates into the training set is known as Corrective labeling.

This technique, in contrast to active learning, necessitates human intervention to opportunistically spot misclassified locations on the predicted map. With this strategy, the labelers are free to make use of their extensive domain expertise to determine which points need to be corrected. The labeled data are fed into the data pipeline to retrain the model.

**Prerequisite**
* Crop mask

## The Corrective Labeling App
The Corrective Labeling App was developed in Google Earth Engine to facilitate the collection of additional labels. Labelers have access to a synchronized view of the crop mask and the high-resolution satellite imagery which enhances the understanding of the landscape and physical features on the ground.

![Corrective labeling App](https://user-images.githubusercontent.com/110104000/224512856-1e298663-d679-4f08-acbb-9ec21ec8f956.png)

From the image above, the green color on the cropland map represents croplands predicted by the model and the yellow color shows non-croplands. The image on the right is a Sentinel-2 true-color composite.


## Examples of corrective labels

![Picture1](https://user-images.githubusercontent.com/110104000/224509360-4bc11045-03be-471d-b6b6-f9a1e50d77f4.png)
In the image above, the crop mask on the left shows a road that was predicted as cropland. The labeler identified this and dropped a marker on it.


![Picture2](https://user-images.githubusercontent.com/110104000/224509409-8d684ef1-7a73-40ff-ba3d-80094e53200a.png) 
The image reveals a built-up area on the Sentinel-2 image that was predicted as a crop in the crop mask.


![Picture3](https://user-images.githubusercontent.com/110104000/224509536-d820bdcb-35af-4554-aa73-8f76b6522082.png)
This non-crop area as highlighted in the Sentinel-2 image was predicted as cropland in the crop mask

## Instructions
Link to the App with detailed instructions:

[Corrective Labeling App for Rwanda](https://aasareansah.users.earthengine.app/view/corrective-labeling-app---rwanda)

[Corrective Labeling App for Kenya](https://aasareansah.users.earthengine.app/view/corrective-labeling-app-kenya)




