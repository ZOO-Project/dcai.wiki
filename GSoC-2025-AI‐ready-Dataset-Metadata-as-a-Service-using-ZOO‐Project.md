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
         * [Week -1](#week--1)
         * [Week 0](#week-0)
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
* Understand the coding style, generating documentation, and the interaction of ZOO-Project with other applications.
* Request writing access to the OSGeo wiki for editing all my project-related information.
* Set up a wiki page to keep track of my progress. 
* Created OSGeo wiki user page and forked ZOO-project repository to GitHub.
* Set up the development environment for the ZOO-project locally.
* Setup wiki page for tracking weekly progress of the project
* Added the links to the wiki page and the public repository in the OSGeo Accepted Students' wiki page.
* Participate in community discussions, meetings, or forums to engage with the project
* Created ZOO-Project wiki page on GitHub and updated the proposal in the zoo repository, where all my weekly reports will be uploaded for feedback and suggestions
* Study GSoC students guide and the OSGeo recommendations for students.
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


### Week -0

TBD

### Week 1

TBD


## First Coding Period

### Week 1

TBD

### Week 2

TBD

### Week 3

TBD

### Week 4

TBD

### Week 5 

TBD

### Week 6 

TBD

## Second Coding Period

### Week 7

TBD

### Week 8

TBD

### Week 9

TBD

### Week 10

TBD

### Week 11

TBD

### Week 12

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