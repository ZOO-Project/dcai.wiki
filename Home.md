# AI-ready Dataset Metadata as a Service using ZOO-Project

![image](https://github.com/dhruvmehtaaa/ZOO-Project/assets/64071840/465a9056-2a35-49af-9d94-cf9b5ff07556)
![image](https://github.com/dhruvmehtaaa/ZOO-Project/assets/64071840/e4fd1760-18b6-4524-8442-f9101f5d747d)
![image](https://github.com/dhruvmehtaaa/ZOO-Project/assets/64071840/9ffd1aba-6fdb-4cce-a3fc-157a3a382b86)
![GSoC](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ8F73S1GJBOzavG9zSAr4sHhK1yFsf2TZHmQ&s)
![image](https://www.osgeo.org/wp-content/themes/roots/assets/img/logo-osgeo.svg)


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