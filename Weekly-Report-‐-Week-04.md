## Week 4 - Report (23th June - 29th June)

## What did I get done this week?
* Implemented STAC to GeoCroissant converter in Python with validation and full metadata preservation.
* Handled `references`, `item_assets`, and `distribution` fields for improved dataset interoperability.
* Introduced custom fields like `geocr:visualizations` and `geocr:summaries` to retain extra STAC context.
* Ensured compliance with Croissant and GeoCroissant specs including checksum, encoding format, and record structure.
* Developed a visual map overlay using Folium for AGB dataset with raster, GPKG tile boundaries, and training data points.
* Validated and exported the final `croissant.json` with support for visualization and external STAC item linking.


## What do I plan on doing next week?
* Generate example conversions from Hugging Face datasets into valid GeoCroissant format.
* Integrate Hugging Face dataset download links (hf.co/datasets/...) as accessURL in the distribution field.
* Validate all generated metadata with mlcroissant to ensure compliance.
* Review viewer compatibility for GeoCroissant metadata on Hugging Face (dataset-viewer behavior).

## Am I blocked on anything?

* No

Links: [STAC to GeoCroissant](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/STAC%20to%20GeoCroissant)
