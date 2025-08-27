## Week 10 - Report (04th Aug - 10th Aug)

## What did I get done this week?
*  Implemented the optional `mlcroissant[geo]` extension for geospatial support.
*  Updated `pyproject.toml` to include all required geo dependencies (`geopandas`, `shapely`, `pyproj`, `rasterio`, `pystac`) under the `[project.optional-dependencies]` section.
*  Developed a robust `stac_to_geocroissant` converter supporting both file and dictionary inputs, with comprehensive mapping of STAC fields to GeoCroissant JSON-LD.
* Validated the workflow by converting sample STAC catalogs to GeoCroissant format and confirming output with the standard `mlcroissant validate` CLI.
* Demonstrated the complete workflow in Jupyter Lab, from installation to conversion and validation.

## What do I plan on doing next week?
* Support for different conversion types, including `[geo]` for GeoCroissant.
* Implement comprehensive test cases for conversions.
* Add an additional validator specifically for GeoCroissant outputs to ensure geospatial metadata integrity.

## Am I blocked on anything?

* No

Links: [`mlcroissant[geo]` extension for geospatial support](https://github.com/HarshShinde0/croissant/tree/harsh/geocroissant/python/mlcroissant/mlcroissant/_src/geo)