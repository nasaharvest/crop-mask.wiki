Once a model is trained is can be deployed for creating a map using the [deploy Github action](https://github.com/nasaharvest/crop-mask/actions/workflows/deploy.yml) 

<img width="958" alt="image" src="https://user-images.githubusercontent.com/25067660/228906314-d2813d91-4e57-4adc-a62f-6d1b64c664d4.png">

The names of available models can be found in the [data/models.json](https://github.com/nasaharvest/crop-mask/blob/master/data/models.json)

The amount of models deployed should be kept below 5 to ensure efficiency at prediction time.

## Useful Commands

Checking which models are currently deployed
```bash
curl $(gcloud run services list --platform managed \
    --filter crop-mask-management-api \
    --limit 1 \
    --format='get(URL)' \
    --project bsos-geog-harvest1 2>&1 | head -n 1)/models
```