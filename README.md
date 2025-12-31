# A Share of Two Cities: Urban Bikeshare Saturation and Expansion

**Using New York's Citibike Saturation as a Reference Model for POGOH**

![Banner featuring both NYC Citibikes and Pittsburgh's POGOH system](https://github.com/agtrinidad/90800-A2-final-project-hnz/blob/a3379f9b907e3a6b1ee1a83f77b35e654f45ad03/data/CITIBIKE-POGOH.png)

A Python-based analysis of two mature and emerging bikeshare systems, both in older American cities, to understand how scale and saturation impact user behavior and inform expansion strategies.

---

## Overview

This study examines the stark contrast between New York City's mature CitiBike system (2,000+ stations) and Pittsburgh's emerging POGOH system (60 stations) to understand how system scale affects ridership patterns and user behavior. By analyzing September 2025 data from both systems, this research provides actionable insights for POGOH's expansion strategy and explores what a fully saturated bikeshare system looks like.

NOTE: Due to size constaints, data is not packaged together with this project. It may be accessed using the link below.

### Key Research Questions

1. How does station density affect usage patterns in saturated vs. emerging systems?
2. What role does urban zoning play in bikeshare station placement and utilization?
3. How do casual riders and members differ in their usage patterns across system scales?
4. What trip distances and durations characterize successful bikeshare usage?
5. Can lessons from CitiBike's maturation inform POGOH's development?

---

## Key Findings

### 1. Saturation Enables User-Optimized Behavior
CitiBike's extensive network allows riders to use the service as intended, serving as a benchmark for emerging systems. With comprehensive coverage, users can make transportation choices based on their actual needs rather than station availability.

### 2. Station Constraints Drive Usage in Emerging Systems
POGOH's limited 60-station network shows usage patterns driven primarily by where stations are located rather than where riders actually want to go. This "supply-driven" behavior contrasts sharply with CitiBike's "demand-driven" patterns.

### 3. Short Trips Fill Transit Gaps
Both systems excel at filling gaps inappropriate for traditional transit:
- **POGOH**: Median ride ~6 minutes, average ~10 minutes, typical distance <1 km
- **CitiBike**: Median distance 1.56 km, with trips extending beyond 14 km (8.7 miles)

### 4. User Behavior Divergence in Low-Saturation Systems
- **POGOH Casual Riders**: Cluster in Golden Triangle and Riverfront (tourist areas)
- **POGOH Members**: Dominate University of Pittsburgh corridor (Oakland campus)
- **CitiBike**: Casual and member behavior converges due to network saturation

---

## Data Sources

### Bikeshare Trip Data
- **CitiBike (NYC)**: September 2025 trip data (~1GB compressed)
  - Source: [CitiBike System Data](https://citibikenyc.com/system-data)
  - Coverage: 2,000+ stations across NYC

- **POGOH (Pittsburgh)**: September 2025 trip data
  - Source: [WPRDC - POGOH Trip Data](https://data.wprdc.org/dataset/pogoh-trip-data)
  - Coverage: 60 stations across Pittsburgh

### Geospatial Data
- **NYC Zoning**: [NYC Open Data - Zoning GIS Data](https://data.cityofnewyork.us/City-Government/Zoning-GIS-Data-Geodatabase/mm69-vrje/)
- **Pittsburgh Zoning**: [WPRDC - Zoning](https://data.wprdc.org/dataset/zoning)
- **POGOH Stations**: [WPRDC - Station Locations](https://data.wprdc.org/dataset/station-locations)

---

## Tools Used

### Data Processing
- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **geopandas** - Geospatial data processing

### Visualization
- **matplotlib** - Static plotting
- **seaborn** - Statistical visualizations
- **plotly** - Interactive charts and maps
- **kaleido** - Static image export
- **Catppuccin Mocha** - Color theme for consistent aesthetics

### Analysis Tools
- Spatial joins for geographic analysis
- Statistical distribution analysis
- Outlier detection (3σ method)
- Origin-destination flow analysis
