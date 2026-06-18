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

2. Provide Copernicus Data Space credentials as environment variables:

```bash
cp .env.example .env
```

Then fill in `.env` with your credentials:

```bash
CDSE_CLIENT_ID="your-client-id"
CDSE_CLIENT_SECRET="your-client-secret"
CDSE_TOKEN_URL="https://identity.dataspace.copernicus.eu/auth/realms/CDSE/protocol/openid-connect/token"
```

You can also export the same values as environment variables if you prefer.

3. Open the notebooks and run the workflow you need.

## Notes

- Large downloaded imagery and intermediate raster outputs are intentionally kept out of the repository.
- This is an archival/portfolio project rather than an actively maintained production codebase.
- If you want to publish it publicly, use a clean history or rotate any credentials that were ever committed before these changes.
