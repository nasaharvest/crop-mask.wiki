[NASA Harvest](https://nasaharvest.org/) is NASA’s Food Security and Agriculture Program. Harvest's mission is to enable and advance the adoption of satellite Earth observations by public and private organizations to benefit food security, agriculture, and human and environmental resiliency in the US and worldwide. We accomplish this through a multidisciplinary and multisectoral Consortium of leading scientists and agricultural stakeholders, led by researchers at the University of Maryland and implemented with our global partners.

AI solutions using satellite Earth observations (EO) are revolutionizing agriculture monitoring and playing critical roles in all aspects of food security monitoring - availability, access, stability, and utilization. EO data make critical information and data necessary to understand the status of these aspects more available, timely, reproducible, scalable, and accurate <sup id="a1">[1](#f1)</sup>. Advances in remote sensing (spatial and temporal resolution) and computational capabilities make EO information more accessible and useful for food security decisions even in previously excluded and under-resourced geographies<sup id="a2">[2](#f2)</sup>. 

High-priority products required for operational agriculture monitoring include cropland masks, crop type maps, crop conditions, crop yield forecast, soil moisture, rainfall, temperature, and evapotranspiration <sup id="a3">[3](#f3)</sup>. Satellite data products used to achieve these high-priority products are defined as essential agricultural variables (EAV) <sup id="a4">[4](#f4)</sup>. This page overviews key AI-EO applications and products.

ADD Framework Diagram-- here 
This diagram summarizes key steps in developing and utilizing AI and EO products, including .......

## Key AI-EO Applications


* **Cropland maps** indicate where crops are growing spatially (Fig.xx), while crop type maps indicate the specific crop is growing in each spatial unit (e.g., maize). In EO-based yield or conditions modeling, these maps are required to restrict the analysis to pixels that include cropland or a specific crop type. Crop-type maps should be updated seasonally because farmers may change crops grown in a particular field<b id="f2">2</b>.

* **Crop yield estimation** The amount of a given crop harvested in a sample area to estimate crop yield. Then the harvested crop is weighed, and the crop yield of the entire field is extrapolated from the sample. Yield estimation is a regression task in which models estimate the crop harvested per unit area (e.g., kg per hectare). Most yield estimation work is done at the regional or national scale, with less work at the field scale \cite{van2020crop,jin2019smallholder}.


* **Field Boundary Delineation** Field boundaries guide sampling and area estimation methods to provide statistically sound estimates of cropped area and are helpful for sub-field assessments of inputs, crop performance, and production \cite{Khairiya2019Delineation}.  Some studies have used instance segmentation methods from computer vision like Mask R-CNN \cite{Meyer2020ADeepLearning}, but most recent work has used semantic segmentation methods like U-Nets followed by post-processing to isolate individual field instances \cite{wang2022unlocking}

* **Pest, Disease, and Anomaly Detection** Techniques leveraging AI and EO can be useful for detecting pest and disease impacts over large areas during the growing season to minimize crop damage \cite{El-Ghany2020AReview}. These approaches could also detect other in-field anomalies, such as nutrient deficiencies or weeds. However, few studies have used AI-EO to detect anomalies over large areas, partly due to limited access to high-resolution satellite datasets and ground-truth labels needed to train and evaluate AI models \cite{gold2021plant}. Current AI techniques for crop disease surveillance mostly focus on in-situ plant disease diagnosis using cell phone images or ground-based robots \cite{Mrisho2020Accuracy}. 



<b id="f1">1</b> : Becker-Reshef, Inbal, et al. "Strengthening agricultural decisions in countries at risk of food insecurity: The GEOGLAM Crop Monitor for Early Warning." Remote Sensing of Environment 237 (2020): 111553.

<b id="f2">2</b> : Nakalembe, Catherine, et al. "A review of satellite-based global agricultural monitoring systems available for Africa." Global Food Security 29 (2021): 100543.

<b id="f3">3</b> :  (https://www.sciencedirect.com/topics/earth-and-planetary-sciences/evapotranspiration) ([Whitcraft et al., 2019]

 <b id="f4">4</b> : ([GEOGLAM, 2019](https://www.sciencedirect.com/science/article/pii/S2211912421000523#b19))