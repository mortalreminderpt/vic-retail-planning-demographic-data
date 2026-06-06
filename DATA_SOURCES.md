# Data Sources And Attribution

This file records source-level licence and attribution notes for the public
datasets stored in this data package. Check the live source pages before
republishing a new version, because data and metadata pages can change.

## DataVic / Vicmap Planning

- Files:
  - `raw/datavic/wyndham_suitable_planning_zones.geojson`
  - `raw/datavic/vic_suitable_planning_zones.geojson`
  - `raw/datavic/vicmap_planning_plan_zone_ckan_metadata.json`
- Source: Vicmap Planning - Planning Scheme Zone Polygon.
- Publisher: Victorian Government / Department of Transport and Planning.
- Source page:
  <https://discover.data.vic.gov.au/dataset/vicmap-planning-planning-scheme-zone-polygon>
- Service endpoint:
  <https://opendata.maps.vic.gov.au/geoserver/wfs?request=GetCapabilities&service=WFS>
- Licence: Creative Commons Attribution 4.0 International.
- Processing note: GeoJSON files are filtered extracts from the WFS service.
  The Victoria extract keeps planning zone codes `ACZ`, `C1Z`, `C2Z`, `MUZ`,
  and `PDZ2`; the Wyndham extract additionally filters to Wyndham.
- Suggested attribution: Based on Vicmap Planning data from the Victorian
  Government, licensed under CC BY 4.0.

## ABS 2021 Census DataPacks

- File: `raw/abs/2021_GCP_SA1_for_VIC_short-header.zip`
- Source: 2021 Census DataPacks, General Community Profile, Statistical Area
  Level 1, Victoria.
- Publisher: Australian Bureau of Statistics.
- Source page:
  <https://www.abs.gov.au/census/find-census-data/datapacks>
- Licence: Creative Commons Attribution 4.0 International, with ABS attribution
  requirements described in the archive readme.
- Processing note: The archive is stored as supplied. Downstream processing may
  select specific GCP tables and join them to SA1 boundaries.
- Suggested attribution for unchanged material: Source: Australian Bureau of
  Statistics.
- Suggested attribution for derived material: Based on Australian Bureau of
  Statistics data.
- ABS acknowledgement requested in the archive readme: ABS data used with
  permission from the Australian Bureau of Statistics.

## ABS ASGS Edition 3 Digital Boundary Files

- Files:
  - `raw/abs/SA1_2021_AUST_SHP_GDA2020.zip`
  - `raw/abs/SA2_2021_AUST_SHP_GDA2020.zip`
  - `raw/abs/SAL_2021_AUST_GDA2020_SHP.zip`
  - `raw/abs/GCCSA_2021_AUST_SHP_GDA2020.zip`
- Source: Australian Statistical Geography Standard (ASGS) Edition 3 digital
  boundary files.
- Publisher: Australian Bureau of Statistics.
- Source page:
  <https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files>
- Licence: Creative Commons Attribution 4.0 International unless otherwise
  noted on the source page or in the archive metadata.
- Processing note: Archives are stored as supplied in GDA2020 Shapefile format.
  Downstream processing may filter to Victoria, remove non-spatial special
  records, and transform geometry to a projected CRS.
- Suggested attribution for unchanged material: Source: Australian Bureau of
  Statistics.
- Suggested attribution for derived material: Based on Australian Bureau of
  Statistics data.

## Digital Atlas / ABS SA2 Population Projections

- Files:
  - `raw/digital_atlas/sa2_population_projections_2022_2032_vic.geojson`
  - `raw/digital_atlas/sa2_population_projections_2022_2032_metadata.json`
- Source: SA2 population projections 2022 to 2032 FeatureServer / Digital
  Atlas of Australia.
- Publisher/custodian noted in metadata: Australian Bureau of Statistics.
- Ownership note in metadata: These projections were prepared by the Australian
  Bureau of Statistics for Geoscience Australia; the projections are not
  official ABS data and are owned by Geoscience Australia.
- Source page:
  <https://digital.atlas.gov.au/datasets/digitalatlas::abs-sa2-population-projections-2022-to-2032/about>
- Service metadata:
  <https://services-ap1.arcgis.com/ypkPEy1AmwPKGNNv/arcgis/rest/services/SA2_PopProj_2232_wide/FeatureServer/0>
- Licence note in metadata: Copyright and creative commons of CC BY 4.0.
- Processing note: The GeoJSON file is a Victoria-only extract from the
  FeatureServer.
- Suggested attribution: Based on SA2 population projections from the Digital
  Atlas of Australia / Australian Bureau of Statistics, licensed under CC BY
  4.0.

## General Reuse Notes

- Do not attribute non-ABS material to the ABS.
- Do not imply endorsement by any source agency.
- Preserve source URLs, licence names, and access/download dates in derived
  publications.
- For transformed or filtered datasets, use "Based on ..." attribution rather
  than "Source: ..." attribution.
