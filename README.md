# Victoria Retail Suitability Source Data

This directory contains public geospatial and demographic source data for
Victoria-focused retail site suitability analysis. The files combine planning
zone geometry, Census small-area attributes, ABS statistical boundaries, and
SA2 population projections.

Recommended standalone GitHub repository name:

`victoria-retail-suitability-source-data`

## Contents

| File | Source | Use | Verification |
|---|---|---|---|
| `raw/datavic/wyndham_suitable_planning_zones.geojson` | DataVic / Vicmap Planning WFS, filtered to Wyndham and suitable supermarket zone codes | Local validation extract for planning-zone logic | Valid GeoJSON, 43 features |
| `raw/datavic/vic_suitable_planning_zones.geojson` | DataVic / Vicmap Planning WFS, filtered to Victoria and suitable supermarket zone codes (`ACZ`, `C1Z`, `C2Z`, `MUZ`, `PDZ2`) | Full Victoria suitable planning-zone layer | Valid GeoJSON, 3988 features |
| `raw/datavic/vicmap_planning_plan_zone_ckan_metadata.json` | DataVic CKAN metadata API | Source metadata and citation support | Valid JSON |
| `raw/abs/2021_GCP_SA1_for_VIC_short-header.zip` | ABS 2021 Census DataPacks, General Community Profile, SA1, Victoria | SA1 population, household, and income attributes | `unzip -t` passed |
| `raw/abs/SA1_2021_AUST_SHP_GDA2020.zip` | ABS ASGS Edition 3 digital boundary files | SA1 polygon boundaries | `unzip -t` passed |
| `raw/abs/SA2_2021_AUST_SHP_GDA2020.zip` | ABS ASGS Edition 3 digital boundary files | SA2 polygon boundaries | `unzip -t` passed |
| `raw/abs/SAL_2021_AUST_GDA2020_SHP.zip` | ABS ASGS Edition 3 digital boundary files | Suburb/locality polygon boundaries | `unzip -t` passed |
| `raw/abs/GCCSA_2021_AUST_SHP_GDA2020.zip` | ABS ASGS Edition 3 digital boundary files | Greater Capital City Statistical Area boundary for Metropolitan Melbourne context | `unzip -t` passed |
| `raw/digital_atlas/sa2_population_projections_2022_2032_vic.geojson` | Digital Atlas / ABS SA2 population projections FeatureServer, filtered to Victoria SA2 codes | SA2 population projection attributes and geometry | Valid GeoJSON, 524 features |
| `raw/digital_atlas/sa2_population_projections_2022_2032_metadata.json` | ArcGIS item metadata for the projection service | Source metadata and citation support | Valid JSON |

## Source URLs

- DataVic Vicmap Planning Scheme Zone Polygon:
  <https://discover.data.vic.gov.au/dataset/vicmap-planning-planning-scheme-zone-polygon>
- DataVic Planning Zone WFS:
  <https://opendata.maps.vic.gov.au/geoserver/wfs?request=GetCapabilities&service=WFS>
- ABS 2021 Census DataPacks:
  <https://www.abs.gov.au/census/find-census-data/datapacks>
- ABS ASGS Edition 3 digital boundary files:
  <https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files>
- Digital Atlas SA2 population projections:
  <https://digital.atlas.gov.au/datasets/digitalatlas::abs-sa2-population-projections-2022-to-2032/about>

## Licensing And Attribution

The source datasets are public sector datasets released under Creative Commons
Attribution 4.0 International (CC BY 4.0), except where a source page states a
different condition. See `DATA_SOURCES.md` for attribution text and source-level
notes.

This repository does not claim endorsement by the Australian Bureau of
Statistics, the Victorian Government, Geoscience Australia, or the Digital Atlas
of Australia.

## GitHub Storage Notes

This data package is approximately 393 MiB. Several zip archives are larger than
50 MiB and one is close to GitHub's 100 MiB regular Git file limit. For a public
GitHub repository, use Git LFS for the raw archives and larger GeoJSON files.

The included `.gitattributes` file marks `*.zip` and `*.geojson` for Git LFS in
a standalone repository. Before committing the raw files in the standalone data
repository, run:

```bash
git lfs install
git lfs track "*.zip" "*.geojson"
```

Alternatively, publish only this README, `DATA_SOURCES.md`,
`checksums.sha256`, and download scripts or instructions, then ask users to
download raw files from the official source URLs.

## Verification

Use the checksum file to verify raw downloads:

```bash
shasum -a 256 -c checksums.sha256
```

ABS boundary archives include non-spatial special records such as
"Migratory - Offshore - Shipping" and "No usual address". These records should
be handled explicitly in downstream spatial processing.
