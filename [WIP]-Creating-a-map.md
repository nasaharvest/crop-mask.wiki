The following instructions will guide you through the process of generating a cropland map using a trained model. 

Prerequisite: Model Training

<img width="1086" alt="image" src="https://user-images.githubusercontent.com/20906703/223230391-c8504ce8-204b-4a52-aa2b-98dace03b851.png">

Open in [Google Colab](https://colab.research.google.com/github/nasaharvest/openmapflow/blob/main/openmapflow/notebooks/create_map.ipynb)
## Instruction

### 1. Setup
Inside the notebook you will be required to paste the content of your `openmapflow.yaml` (also known as the project configuration file).
To locate your project's `openmapflow.yaml`, checkout your `crop-mask` repository.

`openmapflow.yaml` content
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

### 2. Inference configuration
