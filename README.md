# Sentinel Satellite Analysis

Portfolio-style repository with exploratory notebooks for downloading and analyzing Sentinel satellite imagery.

## Project Scope

This project collects a few geospatial experiments around:

- fetching Sentinel-2 optical imagery,
- fetching Sentinel-1 radar imagery,
- downloading ESA WorldCover labels,
- preparing image patches for land-cover classification,
- early experimentation with wet-area and flood-oriented analysis.

The repository is intentionally lightweight and publication-ready: large local datasets, generated rasters, and private credentials are excluded from version control.

## Repository Contents

- `sentinel_fetcher.ipynb` - Sentinel-2 imagery downloader for a selected area of interest.
- `radar_sentinel_fetcher.ipynb` - Sentinel-1 radar imagery downloader focused on wet-terrain exploration.
- `esa_fetcher.ipynb` - ESA WorldCover label downloader and raster preparation notebook.
- `patch_classification_model.ipynb` - early patch-based classification prototype.
- `sentinel_flood_unsupervised.ipynb` - placeholder notebook for unsupervised flood-analysis experiments.

## Setup

1. Create an environment and install dependencies:

```bash
pip install -r requirements.txt
```

2. Create a local environment file:

```bash
cp .env.example .env
```

Then fill in `.env` with your credentials:

```bash
CDSE_CLIENT_ID="your-client-id"
CDSE_CLIENT_SECRET="your-client-secret"
CDSE_TOKEN_URL="https://identity.dataspace.copernicus.eu/auth/realms/CDSE/protocol/openid-connect/token"
TERRASCOPE_USERNAME="your-terracatalogue-username"
TERRASCOPE_PASSWORD="your-terracatalogue-password"
```

`sentinel_fetcher.ipynb` and `radar_sentinel_fetcher.ipynb` use the `CDSE_*` values, while `esa_fetcher.ipynb` uses the `TERRASCOPE_*` values. You can also export the same values as environment variables if you prefer.

3. Open the notebooks and run the workflow you need.

## How To Use The Project

The workflow described in the project report is notebook-driven. In the report, the area of interest is stored in a `config.py` file, but in the current repository version the bounding box and date ranges are defined directly inside the notebooks.

### Recommended execution order

1. Set the area of interest:

- Open the relevant notebook and update the bounding box coordinates (`bbox_coords` or `min_lon`, `max_lon`, `min_lat`, `max_lat`).
- Adjust the acquisition dates to match the season and experiment you want to run.
- The report notes that winter imagery was excluded from training to reduce ambiguity caused by seasonal effects.

2. Download ESA WorldCover labels:

- Run `esa_fetcher.ipynb`.
- This notebook downloads ESA WorldCover tiles for the selected bounding box, merges them into a single raster, and resamples the result to a `2500 x 2500` label image.
- This raster acts as the supervised target for land-cover segmentation.

3. Download Sentinel-2 optical imagery:

- Run `sentinel_fetcher.ipynb`.
- Use it to fetch optical data for the same area of interest.
- According to the report, Sentinel-2 was used as the image input for terrain classification, with emphasis on visible bands plus near-infrared information.

4. Download Sentinel-1 radar imagery:

- Run `radar_sentinel_fetcher.ipynb`.
- This notebook fetches SAR data for the same bounding box.
- The report uses both `VV` and `VH` polarizations, because their relationship helps reveal wet terrain, water bodies, and flood-like anomalies.

5. Prepare patches and train the segmentation model:

- Run `patch_classification_model.ipynb`.
- The report describes splitting the imagery into a `10 x 10` patch grid and training a small UNet-style segmentation model in PyTorch.
- The goal of this stage is to classify land cover and estimate terrain suitability for off-road travel.

6. Run anomaly or flood-oriented analysis:

- Use `sentinel_flood_unsupervised.ipynb` as the starting point for the unsupervised stage.
- In the report, this part is based on Isolation Forest features derived from Sentinel-1 data, especially `VV`, `VH`, and their logarithmic ratio.
- The intended output is an anomaly mask that highlights water-related terrain risk.

7. Combine both outputs:

- The report's final concept combines the supervised terrain mask and the anomaly mask into a final terrain suitability result.
- The target output is a three-level map such as `bad`, `mid`, and `good` for off-road potential.

### Practical notes

- Keep the same bounding box and output resolution across all notebooks so the rasters stay aligned.
- The report uses `2500 x 2500` imagery and labels as the common working size.
- If cloud cover is high, rerun Sentinel-2 acquisition with a narrower date range or stricter filtering.
- For reproducible experiments, keep one area and one season fixed while tuning model or anomaly parameters.
- At the moment, this repository is still exploratory and notebook-based, so some integration steps described in the report may require manual handoff between notebooks.

## Notes

- Large downloaded imagery and intermediate raster outputs are intentionally kept out of the repository.
- This is an archival/portfolio project rather than an actively maintained production codebase.
- If you want to publish it publicly, use a clean history or rotate any credentials that were ever committed before these changes.
