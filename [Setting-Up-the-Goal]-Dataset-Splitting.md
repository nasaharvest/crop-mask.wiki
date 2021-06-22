In [[Setting Up the Goal] Evaluation Metric](https://github.com/nasaharvest/crop-mask/wiki/%5BSetting-Up-the-Goal%5D-Evaluation-Metric) we identified the goal and an evaluation metric to measure if we are doing well. 

The purpose of this page is to identify how we can get data to appropriately generate the evaluation metric. 

# Test Set
Used to give unbiased estimate of performance in the real world.

#### Test set distribution
In order to give an unbiased estimate of performance, the distribution of the test set must match that of the real world.

**Example:** If we are generating a crop mask for Kenya and have an estimate that 10.19% of Kenya was crop in 2015 ([source](https://ourworldindata.org/land-use)), then our test set should contain a similar distribution of crop.

# Validation Set
Used to assess performance and make decisions on how to improve performance.

#### Example decisions based on validation metric
- Should more training data be obtained?
- Is the crop mask accurate enough to be released?
- Should a model hyperparameter be tweaked?

Here, the hold out sample is known as the *validation set*.

#### Can the test set be used as the validation set?
No. If the test set metric is used to make decisions regarding the model, then the test set metric is no longer an unbiased estimate of performance in the real world. 

#### Validation set distribution
- The validation metric is used to make decisions on how to improve model performance. 
- These decision would only be useful if the validation metric was reflective of the test metric. 
- If the validation and test set distribution differ substantially, then the decisions made using the validation metric to improve the model would likely have no meaningful effect on the test metric. 


# Getting the data
#### Methods to generate a validation and test set
*1. Traditional*
- Take all the available training data, and hold out a certain ratio to evaluate the model
- Pros: No to low cost of labeling
- Cons: May not be representative of region of interest

*2. Remote Sensing*
- Randomly sample data points in the region of interest (the sampling regime can differ depending on the use case), have expert labellers label these points and use these to evaluate the model
- Pros: Can be representative of large region of interest
- Cons: Medium cost of labeling

*3. Wall to wall*
- Instead of labelling points, we will do dense labels of a whole area, and use this to evaluate the model
- Pros: Can be representative for small region of interest with consistent land features
- Cons: High cost of labeling


#### Which validation/test set generation method is best for the crop-mask use case?
Since crop-masks are being created for countries (large regions of interest), the *2. Remote Sensing* validation/test set generation method is the most fitting.

If the validation and test set is generated using the *1. Traditional* method then it is highly likely that the dataset is not representative of the large region of interest and thereby the generated metric will not reflect the real world metric.

If the validation and test set is generated using the *3. Wall to wall* method then it is likely that the small region used to generate the datasets is not representative of the large region of interest and thereby the generated metric will not reflect the real world metric.
