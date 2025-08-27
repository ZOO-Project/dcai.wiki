## Week 7 - Report (14th July - 20th July)

## What did I get done this week?
* Generated OGC-TDML JSON for the HLS Burn Scars HF dataset using [hls_burn_scars_tdml.py](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/hls_burn_scars_tdml.py) and [hls_burn_scars_remote_segmentation.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/hls_burn_scars_remote_segmentation.ipynb), with validation and schema compliance ensured using pytdml.

* Converted OGC-TDML JSON to GeoCroissant JSON-LD in the notebook [OGC-TDML_to_GeoCroissant_Conversion.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/OGC-TDML_to_GeoCroissant_Conversion.ipynb), with proper field mapping, validation using mlcroissant, and demonstrated dataset visualization using PyTorch and GDAL.

* Implemented an object-oriented conversion from GeoCroissant JSON-LD back to OGC-TDML JSON using [GeoCroissant_to_OGC-TDML_Conversion.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/GeoCroissant_to_OGC-TDML_Conversion.ipynb) and [geocroissant_converter_ogc-tdml.py](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/geocroissant_converter_ogc-tdml.py), validated with both mlcroissant and pytdml, and demonstrated with visualization examples.

## What do I plan on doing next week?
* NASA UMM-G to GeoCroissant conversion support.

## Am I blocked on anything?

* No

Links: [OGC-TDML to GeoCroissant Support](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/OGC-TDML%20to%20GeoCroissant%20Support)