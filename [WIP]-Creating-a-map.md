The following instructions will guide you through the process of generating a cropland map using a trained model. 

Prerequisite: Model Training

<img width="755" alt="image" src="https://user-images.githubusercontent.com/20906703/224757477-3c928103-0dcd-49f7-a66f-0a4fecff98d0.png">

### 1. Setup

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nasaharvest/openmapflow/blob/main/openmapflow/notebooks/create_map.ipynb)

Inside the notebook, you will be required to paste the content of your `openmapflow.yaml` (also known as the project configuration file).
To locate your project's [`openmapflow.yaml`](https://github.com/nasaharvest/crop-mask/blob/master/openmapflow.yaml), checkout your `crop-mask` repository.

<details>
<summary> openmapflow.yaml content</summary>

```yaml
version: 0.2.1                              #openmapflow version
project: crop-mask                          #gcloud project name
description: NASA Harvest's crop mapping tool
gcloud:
  project_id: bsos-geog-harvest1            #gcloud project id
  location: us-central1                     #location
  bucket_labeled_eo: crop-mask-tifs2        #labeled eo data
  bucket_inference_eo: crop-mask-inference-tifs #eo inference bucket
  bucket_preds: crop-mask-preds2               #prediction bucket
  bucket_preds_merged: crop-mask-preds-merged #merged prediction bucket
data_paths:
  raw_labels: raw                             #csv raw label 
  metrics: models.json.                       #trained model
```
</details>

### 2. Inference configuration
There are a few things needed when configuring the inference:
- Trained model,
- start and end date of the trained model, which is the map year to create. (e.g. 02/01/2020 to 02/01/2021), <!-- sits -->
- and the region of interest (ROI) of the map to create.

Note: When configuring an ROI for the first time, the `New regions` button is used. Subsequently, the ROI configuration will be added to the `Available regions` once the inference run is completed.

#### 2.1. Defining region of interest using a square or rectangle bounding box (bbox).
An easy way to define a region of interest is using a bbox (either square or rectangle) as specified in the inference widget.
You can get a bbox (i.e. lat, lon or min_lat, min_lon, max_lat and max_lon) using [bboxfinder.com](http://bboxfinder.com/). 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/20906703/224814810-675df22a-7dc4-410d-a453-bcdde6224d5a.png">

#### 2.2. Defining region of interest using country administrative boundary (coming soon)

### 3. Run (fast) inference

This process made dense inference easy by using thousands of optimized trained models deployed on Google Cloud Run to make rapid predictions on thousands/millions pixels of satellite time series data.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/20906703/225644510-44ddd835-0db4-448b-9484-7800fc91f660.png">

#### 3.1. Google Cloud Architecture

<img width="500" alt="image" src="https://user-images.githubusercontent.com/20906703/225644882-cde9eb43-1a31-4613-badf-8fb249bd2376.png">

The Openmapflow Google Cloud architecture in the image above facilitates rapid predictions. A brief description of each component:
- When the inference cell is runs, the Earth Engine export Earth observation data according to the inference configuration (within the ROI and time range) into the cloud data storage,
<!-- - this export process triggers the Cloud Run service on which the optimized model is deployed. Within the Cloud Run, the optimized model is packaged into a TorchServe, which is deployed through a docker container into the Google Cloud Run. The Cloud Run is a way -->

- this export process triggers the Cloud Run service in which an optimized model is packaged in a TorchServe and a Docker container. The Cloud Run multiplies the Docker container into thousands based on the number of data available for inference,
- once the Cloud Run makes the prediction, they are saved in the prediction data storage.

#### 3.2. Earth Engine task manager
Monitor Earth Engine exports progress [here.](https://code.earthengine.google.com/tasks)

This process might take minutes or hours, depending on the extent of the ROI.

<img width="250" alt="image" src="https://user-images.githubusercontent.com/20906703/225680162-807fcb43-d806-4852-9319-0344fb0c903b.png">

#### 3.4. Inference Status
Once the export is completed, re-run the Inference_status cell to check the progress on the prediction made.

<img width="250" alt="image" src="https://user-images.githubusercontent.com/20906703/225683323-f1c961ae-66aa-4959-8efe-fe8d0d54d847.png">

- Obtaining input data: The amount of data to be exported by Earth Engine
- Input data available: Amount of data available for prediction
- Prediction made: Amount of prediction data

The amount of prediction made should equal the available data for prediction; therefore, the cell is run multiple times to ensure both are equal.

#### 3.3. Google Cloud logging
There are special cases when both numbers do not equal; this might be due to several issues. Therefore, tracking the inference logging on [gcloud console](https://console.cloud.google.com/logs/) is needed. This only gives an insight into what might be the cause. 


### Tasks
1. Create a map for this region of interest: http://bboxfinder.com/#0.382710,36.223349,0.481584,36.363420
2. 
