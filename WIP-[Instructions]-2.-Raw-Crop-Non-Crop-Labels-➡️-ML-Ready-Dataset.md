# Raw Crop/Non-Crop Labels  ➡️ ML-Ready Dataset

The following instructions show how to transform raw crop/non-crop labels into a ML (machine learning)-ready Earth observation dataset. 
This dataset can then be used for machine learning model training or evaluation.

## Prerequisites
To follow the instruction you should have:
- [x] A cloned `crop-mask` repository on your machine
- [x] The `crop-mask` Python environment setup
- [x] Access to our Google Cloud project
- [x] Some familiarity with [dvc for data versioning](https://dvc.org/doc/start/data-management/data-versioning)

## Instructions

### 1. Setup
Inside a local `crop-mask` directory run the following commands to setup your project for adding data:
```bash
conda activate landcover-mapping                # Activates python environment
gcloud auth application-default login           # Logs into Google Cloud (where data is stored with dvc)
git checkout master                             # Switches to the master branch
git pull                                        # Pulls the latest code (including .dvc versioning files)
dvc pull                                        # Pulls the latest data (using .dvc versioning files)
git checkout -b'Add-data-<YOUR-DATASET-NAME>'   # Creates new branch where your data will be added
```

### 2. Add raw crop/non-crop labels to project
Drag and drop your raw crop/non-crop label file (csv/shp/zip/geojson/txt) into `data/raw` directory. 

Then, run the following commands to add the data to the project:
```bash
dvc commit data/raw  # Updates the data/raw versioning file (data/raw.dvc)
dvc push             # Pushes the latest data/raw folder to Google Cloud

```



- [ ] Raw labels - a file (csv/shp/zip/txt) containing a list of labels and their coordinates (latitude, longitude)

1. Pull the latest data
```bash
dvc pull
```
2. Move raw label files into project's data/raw_labels folder
3. Write a `LabeledDataset` class in `datasets.py` with a `load_labels` function that converts raw labels to a standard format, example:
```python
label_col = "is_crop"

class TogoCrop2019(LabeledDataset):
    def load_labels(self) -> pd.DataFrame:
        # Read in raw label file
        df = pd.read_csv(PROJECT_ROOT / DataPaths.RAW_LABELS / "Togo_2019.csv")

        # Rename coordinate columns to be used for getting Earth observation data
        df.rename(columns={"latitude": LAT, "longitude": LON}, inplace=True)

        # Set start and end date for Earth observation data
        df[START], df[END] = date(2019, 1, 1), date(2020, 12, 31)

        # Set consistent label column
        df[label_col] = df["crop"].astype(float)

        # Split labels into train, validation, and test sets
        df[SUBSET] = train_val_test_split(index=df.index, val=0.2, test=0.2)

        # Set country column for later analysis
        df[COUNTRY] = "Togo"

        return df

datasets: List[LabeledDataset] = [TogoCrop2019(), ...]
```
3. Check your new dataset `load_labels` function
```bash
openmapflow verify TogoCrop2019
```
4. Run dataset creation (can be skipped if automated in CI e.g. in https://github.com/nasaharvest/crop-mask):
```bash
earthengine authenticate    # For getting new earth observation data
gcloud auth login           # For getting cached earth observation data
openmapflow create-datasets # Initiatiates or checks progress of dataset creation
```

5. Push new data to remote storage and new code to Github
```bash
dvc commit && dvc push
git add .
git commit -m'Created new dataset'
git push
```
