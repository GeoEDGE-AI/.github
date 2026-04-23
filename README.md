<div align="center">

<img src="https://app.geoedge.com.au/logo.png" alt="GeoEdge AI" width="120"/>

# GeoEdge AI

**AI-powered geospatial automation for QGIS**

Talk to your GIS data in plain English. No scripting. No tool hunting. Just results.

[![Website](https://img.shields.io/badge/Website-app.geoedge.com.au-1D9E75?style=flat-square)](https://app.geoedge.com.au)
[![QGIS](https://img.shields.io/badge/QGIS-3.28%2B-green?style=flat-square)](https://qgis.org)
[![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey?style=flat-square)]()
[![License](https://img.shields.io/badge/Plugin_License-GPL_v2-blue?style=flat-square)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)

[Download Plugin](https://app.geoedge.com.au) · [Get Started Free](https://app.geoedge.com.au/auth/register) · [View Pricing](https://app.geoedge.com.au/pricing) · [Support](mailto:support@geoedge.com.au)

</div>

---

## What we build

GeoEdge AI makes QGIS accessible to everyone who needs spatial outputs — not just GIS specialists.

Environmental consultants, ecologists, carbon project developers, and planners shouldn't need to know which processing algorithm handles a CRS mismatch, or where to find the dissolve tool. They should be able to describe what they need and get it done.

That's what GeoEdge AI does.

---

## Repositories

| Repository | Description |
|---|---|
| [geoedge-ai-plugin](https://github.com/GeoEdge-AI/geoedge-ai-plugin) | QGIS plugin client — GPL v2 open source |

---

## The plugin

GeoEdge AI is a QGIS plugin that accepts plain-English commands and executes spatial workflows automatically.

```
"Clip the vegetation layer to my project boundary 
 and calculate the area of each plant community type in hectares"
```

```
"Buffer these waterway lines by 50m and highlight 
 any cadastral parcels that overlap the buffer zone"
```

```
"Run an HIR eligibility check on this project area 
 and flag any ineligible zones"
```

```
"Create a map with a legend, scale bar, and north arrow 
 and export it as a PDF"
```

**Key capabilities:**
- 25+ built-in spatial tools — buffer, clip, intersect, dissolve, raster analysis, zonal statistics, and more
- Australian regulatory workflows — HIR eligibility, ACCU methodology, PCT/SVTM classification, FullCAM
- Automatic CRS mismatch detection and resolution
- Print-ready map export with full cartographic elements
- Session undo for every action taken

---

## Who uses GeoEdge AI

Built for Australian environmental consulting firms, carbon project developers, ecologists, and spatial analysts who need GIS outputs without needing to be GIS experts.

Target users include professionals at environmental consultancies, carbon developers, state and federal government agencies working with native vegetation datasets, catchment boundaries, cadastre, and regulatory spatial layers.

---

## Architecture

The QGIS plugin in this organisation is a GPL-licensed client. All AI reasoning, domain knowledge, and regulatory logic runs on GeoEdge's cloud backend — your GIS data (geometries, attributes, credentials) never leaves your machine.

```
Your machine                          GeoEdge cloud
─────────────────                     ─────────────────────────────
QGIS + GeoEdge plugin    ←────────→   AI agent + orchestration
  Layer names, CRS,                   Australian regulatory knowledge
  field names, query                  HIR / ACCU / PCT domain logic
  (no geometry, no data)              OKB self-healing engine
```

---

## Get started

1. [Create a free account](https://app.geoedge.com.au/auth/register) — no credit card required
2. [Download the plugin](https://app.geoedge.com.au)
3. Install via **Plugins → Manage and Install Plugins → Install from ZIP** in QGIS
4. Log in and start describing what you need

---

## Contact

- **Website:** [app.geoedge.com.au](https://app.geoedge.com.au)
- **Support:** [support@geoedge.com.au](mailto:support@geoedge.com.au)
- **Issues:** [github.com/GeoEdge-AI/geoedge-ai-plugin/issues](https://github.com/GeoEdge-AI/geoedge-ai-plugin/issues)

---

<div align="center">
Built in Australia for the Australian spatial and environmental industries.
</div>
