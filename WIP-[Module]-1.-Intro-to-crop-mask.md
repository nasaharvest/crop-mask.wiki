## What is the crop-mask project?
The crop-mask project consists of methods and data used for training, evaluating and making regional scale predictions with machine learning models. The project is built using the [OpenMapFlow](https://github.com/nasaharvest/openmapflow) library. The below diagram demonstrates the core utility of crop-mask.
<img width="856" src="https://user-images.githubusercontent.com/25067660/223223494-a673d3a4-ea38-422d-a7c2-0de9a395cb74.png"/>

## Why is crop-mask needed?
The crop-mask project is a core component of the agricultural monitoring work at NASA Harvest Machine Learning.
<img width="856" alt="image" src="https://user-images.githubusercontent.com/25067660/223228473-759444f8-c14b-4959-8afa-face3990c788.png">


## How does crop-mask work?

At a high level, crop-mask contributors do at least one of the following: 
1. Label satellite time series data (not shown on diagram), 
2. Analyze data and run the data pipeline to create machine learning ready datasets, 
3. Train machine learning models using new datasets, 
4. Create predicted cropland maps using trained models,
5. Analyze and improve predicted cropland maps (not shown in diagram).

<img width="722" alt="image" src="https://user-images.githubusercontent.com/25067660/223229067-467ac0ed-c7f8-4826-84d0-3cbf803351a8.png">

## Tutorial
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nasaharvest/openmapflow/blob/main/openmapflow/notebooks/tutorial.ipynb)

OpenMapFlow contains a `crop-mask-example` mini-project along with a colab notebook tutorial for training a model. The tutorial can be accessed by clicking the above "Open In Colab" button. An accompanying video is available [here](https://www.youtube.com/watch?v=UHEUB4RSAi4).

