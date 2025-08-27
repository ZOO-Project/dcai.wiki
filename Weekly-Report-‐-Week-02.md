## Week 2 - Report (9th June - 15th June)

## What did I get done this week?
*  **Parsed GeoCroissant metadata**: Implemented a parser to convert GeoCroissant metadata (`croissant.json`) into a valid STAC `Item` object using `pystac`.
* **Mapped fields between GeoCroissant and STAC**: Documented and translated key fields (e.g., `identifier` → `id`, `distribution` → `assets`, etc.).
* **Handled spatial and temporal metadata**: Inferred geometry, bounding box, and temporal coverage (start, end, midpoint) from metadata and description.
*  **Asset management**: Mapped Croissant `distribution` to STAC `assets`, inferred correct `media_type`, and added roles (e.g., `data`, `metadata`, `documentation`).
* **STAC extensions support**: Added support for the [STAC Table Extension](https://github.com/stac-extensions/table) and integrated column metadata using `pystac.extensions.table`.
* **Output and validation**: Generated and saved a valid STAC item (`stac_item.json`) and confirmed validity using `stac-validator`.

## What do I plan on doing next week?
* Create a working example to convert GeoCroissant metadata into DCAT format.
* Document how GeoCroissant fields map to DCAT properties.
* Reuse and clean up code from the STAC conversion for DCAT use.
* Explore ways to validate the DCAT output using SHACL or JSON-LD tools.
## Am I blocked on anything?

* No

Links: [GeoCroissant to STAC](https://github.com/HarshShinde0/ZOO-AI-DATASET-MAAS/tree/main/GeoCroissant%20to%20STAC)
