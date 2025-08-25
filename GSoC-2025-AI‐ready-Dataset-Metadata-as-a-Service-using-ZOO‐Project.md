Table of Contents
=================

   * [Proposal](#proposal)
      * [Brief Description](#brief-description)
      * [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
      * [Deliverables](#deliverables)
      * [Detailed Proposal](#detailed-proposal)
   * [Participants](#participants)
   * [Timeline](#timeline)
      * [Community Bonding Period](#community-bonding-period)
      * [First Coding Period](#first-coding-period)
         * [Week 1](#week-1)
         * [Week 2](#week-2)
         * [Week 3](#week-3)
         * [Week 4](#week-4)
         * [Week 5](#week-5)
         * [Week 6](#week-6)
      * [Second Coding Period](#second-coding-period)
         * [Week 7](#week-7)
         * [Week 8](#week-8)
         * [Week 9](#week-9)
         * [Week 10](#week-10)
         * [Week 11](#week-11)
         * [Week 12](#week-12)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Final Report](#final-report)

# Proposal

## Brief Description

The project aims to enhance the ZOO-Project with native support for GeoCroissant metadata, enabling AI-ready geospatial datasets. It will provide tools for metadata generation, validation, and integration with platforms like STAC, Earth Engine, and HuggingFace, along with data-centric AI workflows for improving dataset quality.


## State of the Project Before GSoC

While the ZOO-Project already offers solid support for OGC-compliant geoprocessing, it currently doesn’t have built-in support for GeoCroissant—a metadata standard designed specifically for AI-ready geospatial datasets. There are no tools available within ZOO to help users create or validate this kind of metadata or to connect easily with existing platforms like STAC, Earth Engine, or machine learning hubs like HuggingFace and Kaggle. It also lacks workflows that can help users check the quality of their training data or fix common issues like annotation errors or bias. This project aims to fill those gaps and bring these much-needed features to the ZOO-Project. 

## Deliverables

 * Integration of GeoCroissant metadata support into ZOO-Project as OGC API – Processes
 * Services for metadata generation, validation, and conversion from STAC, Earth Engine, HuggingFace, and Kaggle
 * REST endpoints for metadata hosting and JSON-LD-based service chaining
 * Implementation of Data-Centric AI workflows using Cleanlab for label noise and bias detection
 * Interoperability tools for STAC, OGC TrainingDML, and MLCommons Croissant formats
 * Full test suite, example datasets, and usage tutorials
 * Comprehensive documentation and project wiki with deployment guides

## Detailed Proposal 

[Detailed Proposal Link (Google Doc)](https://docs.google.com/document/d/1NR6pFCA0NQ3yt-AGIOzPMbDStcnomwM2OVoR10Y8OHI/edit?usp=sharing)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | [@cOsprey](https://github.com/cOsprey)| Chetan Mahajan |
| 2nd Mentor | [@gfenoy](https://github.com/gfenoy) | Gérald Fenoy |
| Student Developer | [@HarshShinde0](https://github.com/HarshShinde0) | Harsh Shinde |

# Timeline

## Community Bonding Period

* Introduce myself to the community, interact with my mentors, and learn more about ZOO-Project.
* Study GSoC students guide and the OSGeo recommendations for students.
* Understand the coding style, generating documentation, and the interaction of ZOO-Project with other applications.
* Request writing access to the OSGeo wiki for editing all my project-related information.
* Created OSGeo wiki user page and forked ZOO-project repository to GitHub.
* Set up the development environment for the ZOO-project locally.
* Setup wiki page for tracking weekly progress of the project
* Added the links to the wiki page and the public repository in the OSGeo Accepted Students' wiki page.
* Participate in community discussions, meetings, or forums to engage with the project
* Created ZOO-Project wiki page on GitHub and updated the proposal in the zoo repository, where all my weekly reports will be uploaded for feedback and suggestions

### Community Bonding Period Report 
  * Created [OSGeo profile](https://wiki.osgeo.org/wiki/User:HarshShinde) and linked it to the GSoC 2025 [Accepted Students wiki page](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_2025_Accepted#Accepted_Proposals).
  * Set up [project wiki page](https://github.com/HarshShinde0/HarshShinde0/ZOO-AI-DATASET-MAAS/wiki/GSoC-2025-AI‐ready-Dataset-Metadata-as-a-Service-using-ZOO‐Project) with project summary, and placeholders for weekly reports and deliverables.
  * Initialized the basic folder structure for implementing the AI-ready Dataset Metadata as a Service using ZOO-Project.
  * Explored the ZOO-Project codebase and identified integration points relevant to GeoCroissant metadata generation and Earth Engine data ingestion.
  * Interacted with mentors and participated in community discussions for onboarding and project clarity.

### Plans for the Coding Period
  * Start implementing **Time Series Integration** using the **Earth Engine Catalog**, aligned with the **GeoCroissant** metadata model.
  * Develop Python scripts to fetch and preprocess time series data from **Google Earth Engine** and the **CEDA Portal**. 
  * Design and generate valid **GeoCroissant-compliant JSON-LD metadata files** for the retrieved datasets.
  * Set up and test **Earth Engine** and **CEDA data ingestion workflows**, including documentation for reproducibility.

### Am I blocked on anything?
  * No, I am not currently blocked on anything.

---

## First Coding Period

### Week 1

* Week 1 - Report (June 2nd - June 8th)

### What did I get done this week?

* Explored the `GeoCroissant` data format and the `mlcroissant` Python library.
* Installed and configured required Python packages (`mlcroissant`, `rasterio`, `datasets`, `torch`, etc.) for geospatial machine learning workflows.
* Programmatically generated Croissant-compatible JSON-LD metadata for the HLS Burn Scars dataset using the `mlcroissant` library.
* Validated the metadata and resolved warnings related to missing fields (`citeAs`, `datePublished`, `version`).
* Created a custom Hugging Face dataset loading script (`hls.py`) for the HLS Burn Scars dataset, enabling seamless integration with the `datasets` library.
* Loaded and explored the dataset’s training split using the custom script and 
visualized sample satellite images and corresponding annotation masks using `rasterio` and `matplotlib`.
* Developed a PyTorch data pipeline (`BurnScarsDataset`) to handle loading and preprocessing of geospatial image-mask pairs.
* Implemented a U-Net architecture in PyTorch and trained the model.

### Am I blocked on anything?

* No
---

### Week 2 - Report (June 9th - June 15th)

**What did I get done this week?**

*  **Parsed GeoCroissant metadata**: Implemented a parser to convert GeoCroissant metadata (`croissant.json`) into a valid STAC `Item` object using `pystac`.
* **Mapped fields between GeoCroissant and STAC**: Documented and translated key fields (e.g., `identifier` → `id`, `distribution` → `assets`, etc.).
* **Handled spatial and temporal metadata**: Inferred geometry, bounding box, and temporal coverage (start, end, midpoint) from metadata and description.
*  **Asset management**: Mapped Croissant `distribution` to STAC `assets`, inferred correct `media_type`, and added roles (e.g., `data`, `metadata`, `documentation`).
* **STAC extensions support**: Added support for the [STAC Table Extension](https://github.com/stac-extensions/table) and integrated column metadata using `pystac.extensions.table`.
* **Output and validation**: Generated and saved a valid STAC item (`stac_item.json`) and confirmed validity using `stac-validator`.

### Am I blocked on anything?

* No
---
### Week 3
**What did I get done this week?**

* **Implemented `geocroissant_to_geodcat.py`:** Developed a modular Python script to convert GeoCroissant metadata (`croissant.json`) into GeoDCAT-compliant RDF using `rdflib`, designed for reuse and automation.
* **Created `conversion-geodcat-notebook.ipynb`:** Built a companion Jupyter notebook that demonstrates and explains the GeoCroissant-to-GeoDCAT conversion process interactively, including validation, RDF inspection, and querying.
* **Mapped GeoCroissant to GeoDCAT vocabulary:** Defined and applied a consistent mapping between metadata fields (e.g., `name → dct:title`, `distribution → dcat:Distribution`, etc.), ensuring semantic accuracy across standards.
* **Handled spatial and temporal dimensions:** Programmed extraction and representation of `temporalExtent` (`startDate`, `endDate`) and `spatialExtent` (`dct:spatial`) using controlled vocabularies and persistent URIs.
* **Generated and structured distributions:** Translated each `distribution` into a `dcat:Distribution`, enriched with access URLs, media types, checksum validation (SHA256), and hierarchical relationships (`isPartOf`, `hasPart`).
* **Produced interoperable RDF outputs:** Serialized final metadata into both `JSON-LD` (`geodcat.jsonld`) and `Turtle` (`geodcat.ttl`) formats to support semantic web integration and catalog ingestion.
* **Validated with SHACL constraints:** Used `pyshacl` to confirm conformance of the RDF graphs to GeoDCAT structural requirements, improving metadata robustness and quality.
* **Audited metadata via querying:** Inspected and extracted key elements such as `dcat:distribution` and `dcat:accessURL` from the RDF graph to verify completeness and correctness of dataset access metadata.

### Am I blocked on anything?

* No
----
### Week 4

**What did I get done this week?**
* Implemented STAC to GeoCroissant converter in Python with validation and full metadata preservation.
* Handled `references`, `item_assets`, and `distribution` fields for improved dataset interoperability.
* Introduced custom fields like `geocr:visualizations` and `geocr:summaries` to retain extra STAC context.
* Ensured compliance with Croissant and GeoCroissant specs including checksum, encoding format, and record structure.
* Developed a visual map overlay using Folium for AGB dataset with raster, GPKG tile boundaries, and training data points.
* Validated and exported the final `croissant.json` with support for visualization and external STAC item linking.

### Am I blocked on anything?

* No
---
### Week 5 

**What did I get done this week?**

**GeoCroissant Implementation**: Successfully integrated GeoCroissant support into Hugging Face’s dataset viewer for geospatial datasets.

* **Implementation**: `services/worker/src/worker/job_runners/dataset/croissant_crumbs.py`
* **Tests**: `services/worker/tests/job_runners/dataset/test_croissant_crumbs.py`
  
* Geospatial File Detection: Added detection logic for common geospatial file formats including:
`.tif`, `.shp`, `.geojson`, `.kml`, `.gpkg`, and other widely-used formats.

* GeoCroissant Context Integration: Extended the Croissant JSON-LD context to include GeoCroissant-specific properties: `geo:lat`, `geo:long`, `geo:alt`, `geo:accuracy`, `geo:timestamp`. These properties are conditionally added only when geospatial files are detected.
* Testing & Documentation: Created and ran extensive test suites to verify GeoCroissant context inclusion and geospatial file detection logic. All tests passed successfully in the `croissant-test` environment.
* Code Management: Cleaned up temporary files, maintained production-ready code, and pushed implementation to GitHub fork.

### Am I blocked on anything?

* No
---
### Week 6 

**What did I get done this week?**
* Explored and analyzed the NASA POWER Zarr timeseries datacube using AWS S3 and Xarray.
* Loaded and inspected the datacube structure, including dimensions, variables, and metadata.
* Developed and validated functions to convert the Zarr datacube into GeoCroissant JSON-LD, with type inference and metadata cleaning.
* Converted both the full datacube and a targeted 2020 T2M subset into GeoCroissant format, adding detailed monthly descriptions.
* Validated the GeoCroissant metadata using `mlcroissant` tools to ensure compliance.
* Processed the 2020 T2M timeseries into monthly subsets and created visualizations of monthly and annual patterns. 

### Am I blocked on anything?

* No
---
## Second Coding Period

### Week 7

**What did I get done this week?**

* Generated OGC-TDML JSON for the HLS Burn Scars HF dataset using [hls_burn_scars_tdml.py](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/hls_burn_scars_tdml.py) and [hls_burn_scars_remote_segmentation.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/hls_burn_scars_remote_segmentation.ipynb), with validation and schema compliance ensured using pytdml.

* Converted OGC-TDML JSON to GeoCroissant JSON-LD in the notebook [OGC-TDML_to_GeoCroissant_Conversion.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/OGC-TDML_to_GeoCroissant_Conversion.ipynb), with proper field mapping, validation using mlcroissant, and demonstrated dataset visualization using PyTorch and GDAL.

* Implemented an object-oriented conversion from GeoCroissant JSON-LD back to OGC-TDML JSON using [GeoCroissant_to_OGC-TDML_Conversion.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/GeoCroissant_to_OGC-TDML_Conversion.ipynb) and [geocroissant_converter_ogc-tdml.py](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/OGC-TDML%20to%20GeoCroissant%20Support/geocroissant_converter_ogc-tdml.py), validated with both mlcroissant and pytdml, and demonstrated with visualization examples.

### Am I blocked on anything?

* No
---

### Week 8

**What did I get done this week?**
* Established an end-to-end workflow from NASA Earthdata authentication through cloud coverage filtering to UMM-G data acquisition.
* Implemented a NASA UMM-G to GeoCroissant RAW converter with field mapping analysis and identified unmapped attributes during conversion.
* Implemented a complete NASA UMM-G to GeoCroissant conversion with zero data loss, comprehensive field mapping, and Croissant format validation.
* **GeoCroissant Schema Extensions**: Added 10 new extension categories (`geocr:bandCalibration`, `geocr:dataScaling`, `geocr:administrativeMetadata`, `geocr:productInformation`, `geocr:qualityAssessment`, `geocr:rasterData`, `geocr:spectralBands`, `geocr:temporalExtent`, `geocr:customProperties`, `geocr:relatedUrls`) to capture all NASA UMM-G fields.
* **Croissant Format Validation**: Integrated the MLCommons Croissant validator to ensure schema compliance and proper JSON-LD structure validation.
* **JSON Visualization Pipeline**: Created a comprehensive satellite imagery visualization system that processes GeoCroissant JSON metadata and renders multi-spectral band analysis.

### Am I blocked on anything?

* No
---

### Week 9

**What did I get done this week?**
*  Created the workflow in [ceda.ipynb](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/CEDA%20UK%20to%20GeoCroissant%20Support/ceda.ipynb) to convert CEDA data to GeoCroissant format.
* Installed required packages (`mlcroissant` and `ceda-datapoint`) and set up the environment.
* Implemented a search for CMIP6 climate data with specific filters using the CEDA DataPoint client.
* Collected cloud-optimized assets and explored datasets, metadata, and attributes.
* Generated GeoCroissant-compliant metadata and saved it as [cmip6_geocroissant_metadata.json](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/blob/main/CEDA%20UK%20to%20GeoCroissant%20Support/cmip6_geocroissant_metadata.json).
* Demonstrated how to load and visualize climate data using the generated metadata.
* Documented the entire process in the notebook with detailed explanations and examples.

### Am I blocked on anything?

* No
---

### Week 10
**What did I get done this week?**
*  Implemented the optional `mlcroissant[geo]` extension for geospatial support.
*  Updated `pyproject.toml` to include all required geo dependencies (`geopandas`, `shapely`, `pyproj`, `rasterio`, `pystac`) under the `[project.optional-dependencies]` section.
*  Developed a robust `stac_to_geocroissant` converter supporting both file and dictionary inputs, with comprehensive mapping of STAC fields to GeoCroissant JSON-LD.
* Validated the workflow by converting sample STAC catalogs to GeoCroissant format and confirming output with the standard `mlcroissant validate` CLI.
* Demonstrated the complete workflow in Jupyter Lab, from installation to conversion and validation.
### Am I blocked on anything?

* No
---

### Week 11
**What did I get done this week?**
* Added new functionality to `geo/converters.py` for enhanced geospatial data conversion.
* Created `geo/converters_test.py` with unit tests to ensure reliability of the new converter logic.
* Improved handling of geospatial formats and edge cases in the converter.
*  Validated the new converter with both sample and real geospatial datasets, confirming correct output.
### Am I blocked on anything?

* No
---

### Week 12
**What did I get done this week?**
* Added new functionality to `geo/stac_converters.py` and `geo/nasa_umm_g_converter.py` for enhanced geospatial data conversion.
* Created `geo/stac_converters_test.py` and `geo/nasa_umm_g_converter_test.py` with unit tests to ensure reliability of the new converter logic.
* Improved handling of geospatial formats and edge cases in the converters.
* Validated the new converters with both sample and real geospatial datasets, confirming correct output.
### Am I blocked on anything?

* No
TBD

# Log of Pull Requests

Link to all the Pull Requests made in GSoC ZOO-Project repository

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
|   -  |    -    | -   |  -   |
 


# Final Report

TBD

**Potential Future Work:**

TBD

**Links:**

- **Pull Requests:**
  - **Final Pull Request:** TBD

  - **Intermediate pull requests:** TBD