# Title and Organization

* **Project:** AI-ready Dataset Metadata as a Service using ZOO-Project
* **Organization:** OSGeo (Open Source Geospatial Foundation), ZOO-Project

# Project Description

The project aims to enhance the ZOO-Project with native support for GeoCroissant metadata, enabling AI-ready geospatial datasets. It will provide tools for metadata generation, validation, and integration with platforms like STAC, Earth Engine, and HuggingFace, along with data-centric AI workflows for improving dataset quality.

# State of the Project Before GSoC

While the ZOO-Project already offers solid support for OGC-compliant geoprocessing, it currently doesn’t have built-in support for GeoCroissant—a metadata standard designed specifically for AI-ready geospatial datasets. There are no tools available within ZOO to help users create or validate this kind of metadata or to connect easily with existing platforms like STAC, Earth Engine, or machine learning hubs like HuggingFace and Kaggle. It also lacks workflows that can help users check the quality of their training data or fix common issues like annotation errors or bias. This project aims to fill those gaps and bring these much-needed features to the ZOO-Project.

# Potential Future Work

# Benefits to the community/Additions the project will bring to the software:

# Outcomes of this GSoC
## The various components tested as part of GSoC are:

# Future Work
Expanding support to platforms like OpenML through geospatial attribute addons and finalizing pending integrations, such as Hugging Face dataset viewer compatibility, will make the ecosystem more robust, accessible, and widely adoptable.

# What I Have Learned

- **Real-World Experience:** GSoC 2025 and my work with the ZOO-Project gave me the opportunity to contribute to meaningful, real-world projects in the open-source ecosystem. This experience helped me bridge the gap between theory and practice by applying my knowledge to create AI-ready geospatial metadata tools.

- **Hands-On Coding:** Throughout the project, I wrote code, developed new features, resolved bugs, and worked on improving the integration of GeoCroissant. These practical tasks sharpened my problem-solving skills and deepened my understanding of software development workflows.

- **Mentorship:** Collaborating with experienced mentors was a significant part of this journey. Their guidance and constructive feedback not only helped me overcome technical challenges but also shaped the way I approach complex problems.

- **Collaboration:** Working within a distributed team taught me the importance of collaborative development practices. I became comfortable with version control systems, code reviews, and pull request workflows all essential skills in modern open-source projects.

- **Networking:** This project connected me with a vibrant global network of developers, researchers, and open-source enthusiasts in the geospatial AI field. Building these connections has opened up possibilities for future collaborations and valuable professional relationships.

- **Project Management:** Managing tasks, planning milestones, and delivering updates on time were crucial aspects of this experience. It taught me how to stay organized and maintain steady progress in a dynamic development environment.

- **Communication Skills:** Regularly documenting my work and sharing progress with mentors and the community helped me improve my written and professional communication. Clear communication made collaboration smoother and ensured everyone stayed aligned.

- **Open-Source Culture:** Being part of this project reinforced the importance of transparency, community involvement, and collaborative growth values that I will carry forward in my future contributions to open-source.

# Log of Pull Requests

Link to all the Pull Requests made in GSoC Project

| Pull Request / Commit                                                                                                                     | Description                                                          | Date         | Status                |
|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|--------------|-----------------------|
| [Introduction to Geocroissant](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/Introduction%20to%20Geocroissant)           | Introduction and basics of GeoCroissant                              | 08/06/2025   | OK                    |
| [GeoCroissant to STAC](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/GeoCroissant%20to%20STAC)                          | GeoCroissant to STAC conversion                                      | 15/06/2025   | OK                    |
| [GeoCroissant to GeoDCAT](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/GeoCroissant%20to%20GeoDCAT)                    | GeoCroissant to GeoDCAT transformation                               | 22/06/2025   | OK                    |
| [STAC to GeoCroissant](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/STAC%20to%20GeoCroissant)                          | STAC to GeoCroissant mapping                                         | 29/06/2025   | OK                    |
| [#3212: GeoCroissant support for HF](https://github.com/huggingface/dataset-viewer/pull/3212)                                            | GeoCroissant support into Hugging Face’s dataset viewer               | 07/07/2025   | Open                  |
| [Datacube to GeoCroissant](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/Datacube%20to%20GeoCroissant)                  | Datacube to GeoCroissant conversion                                  | 13/07/2025   | OK                    |
| [OGC-TDML to GeoCroissant Support](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/OGC-TDML%20to%20GeoCroissant%20Support)| OGC-TDML to GeoCroissant support                                     | 20/07/2025   | OK                    |
| [NASA-UMM to GeoCroissant](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/NASA-UMM%20to%20GeoCroissant)                  | NASA-UMM to GeoCroissant mapping                                     | 27/07/2025   | OK                    |
| [CEDA UK to GeoCroissant Support](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/CEDA%20UK%20to%20GeoCroissant%20Support)| CEDA UK to GeoCroissant support                                      | 30/08/2025   | OK                    |
| [e19ded4: mlcroissant[geo] extension for geospatial support](https://github.com/HarshShinde0/croissant/commit/e19ded4e40a98ee1c360f5704d905250040c7c76) | mlcroissant[geo] extension for geospatial support                    | 11/08/2025   | In Progress to merge  |
| [b42f1e3: Functionality to geo/converters.py for enhanced geospatial data conversion](https://github.com/HarshShinde0/croissant/commit/b42f1e3cf883184fe8b5029f116e859499a1f45a) | Functionality to geo/converters.py for enhanced geospatial conversion| 17/08/2025   | In Progress to merge  |
| [a437352: Nasa UMM-G Converter](https://github.com/HarshShinde0/croissant/commit/a4373523190fc0271ea276a4530ed1f000e1a986)              | Nasa UMM-G Converter                                                 | 25/08/2025   | In Progress to merge  |

# Links

* **Weekly Reports & Updates:** [View Weekly Reports](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/wiki)
* **Project Proposal:** [Google Docs Proposal](https://docs.google.com/document/d/1NR6pFCA0NQ3yt-AGIOzPMbDStcnomwM2OVoR10Y8OHI/edit?usp=sharing)
* **GitHub Repository:** [ZOO AI DATASET MAAS Repository](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS)
* **Project Wiki:** [Project Wiki Home](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/wiki)
* **Final Report:** [View Final Report](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/wiki/Final-Report)
