# Land Information Management System (LIMS)

An interactive web map demonstrating a basic Land Information Management System built by digitizing land parcels from a basemap, storing them in a spatial database, and publishing a public-safe visualization using Folium and GitHub Pages.

🔗 **Live Map:** [https://spatial-analyst.github.io/lims/](https://spatial-analyst.github.io/lims/)

## ⚠️ Disclaimer (Dummy Data Only)

* All parcel geometries, attributes, and attached popup information in this project are **dummy/synthetic datasets** created strictly for demonstration and learning purposes.
* They do **not** represent real land ownership, official records, or actual legal parcel details.
* Any resemblance or match to real-world parcel numbers, areas, or locations is **purely coincidental**.

## How It Was Built

1. **Digitization:** Land parcels were digitized from a basemap.
2. **Spatial Database Storage:** The digitized polygons and their dummy attributes were stored in a **PostgreSQL / PostGIS** database.
3. **Selective Data Retrieval:** Using GeoPandas (`read_postgis`), only non-sensitive, public-facing columns were queried from the database:
   * `parcel_number` *(dummy)*
   * `area_sqm` *(dummy)*
   * `title_deed_availability` *(dummy)*
   * `geom` *(parcel geometry)*
4. **Visualization & Deployment:** The filtered dataset was visualized as an interactive web map using **Folium** (Leaflet.js) and exported as a static `index.html` hosted on **GitHub Pages**.

## Privacy & Data Protection

Because static web maps embed their GeoJSON data directly in the browser, sensitive fields—such as **landowner names, email addresses, phone numbers, and other personal or private records**—were intentionally **not retrieved** from the database and are **not included** in the published map.

## Real-World Applications

When connected to verified, authoritative cadastral data and role-based access controls, this architecture can support:

* **County & Municipal Land Registries:** Providing citizens with a transparent public portal to verify parcel numbers, approximate areas, and title deed availability without exposing private owner information.
* **Property Valuation & Land Rates Collection:** Helping local governments link parcel geometries to land rate billing, track payment compliance, and identify unmapped or under-assessed properties.
* **Urban Planning & Zoning:** Assisting planners in monitoring subdivision trends, identifying available land for infrastructure projects, and enforcing land-use regulations.
* **Dispute Resolution & Due Diligence:** Enabling buyers, surveyors, and legal teams to cross-check parcel boundaries and basic status before initiating formal land searches or transactions.
* **Utility & Infrastructure Management:** Serving as a spatial reference layer for water, electricity, road, and fiber-optic network routing across residential and commercial plots.

## Usage

1. Open the [live map](https://spatial-analyst.github.io/lims/).
2. Click on any land parcel polygon to view its available dummy information in a popup.
