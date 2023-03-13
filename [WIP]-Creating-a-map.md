The following instructions will guide you through the process of generating a cropland map using a trained model. 

Prerequisite: Model Training

<img width="755" alt="image" src="https://user-images.githubusercontent.com/20906703/224757477-3c928103-0dcd-49f7-a66f-0a4fecff98d0.png">


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nasaharvest/openmapflow/blob/main/openmapflow/notebooks/create_map.ipynb)

## Instruction

### 1. Setup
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
#### 2.1. Defining region of interest using a square or rectangle bounding box (bbox).
An easy way to define a region to its map is using bbox (either square or rectangle) as required in the inference widget.
You can get a bbox (i.e. lat, lon or min_lat, min_lon, max_lat and max_lon) using [bboxfinder.com](http://bboxfinder.com/). Make sure you 
<img width="751" alt="image" src="https://user-images.githubusercontent.com/20906703/224814810-675df22a-7dc4-410d-a453-bcdde6224d5a.png">

#### 2.2. Earth Engine task manager
Monitor Earth Engine data exports progress [here.](https://code.earthengine.google.com/tasks)

#### 2.3. Gcloud logging
Check inference logging on [gcloud](https://console.cloud.google.com/logs/)

### Tasks
1. Create a map for this region of interest: http://bboxfinder.com/#0.382710,36.223349,0.481584,36.363420
2. 
