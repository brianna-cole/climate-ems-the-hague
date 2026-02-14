# Climate Stress Testing of Emergency Response Networks (climate-ems-the-hague)
Climate stress testing of EMS response networks in The Hague using spatial network analysis in R.

## Case Study: The Hague, Netherlands

> **Work in Progress:** This repository represents an initial design and scoping phase of the project. MVP implementation is ongoing.


---

## Executive Summary

Extreme weather events are increasing in frequency and intensity across Europe, posing growing risks to critical infrastructure and public health systems. Emergency Medical Services (EMS) are particularly vulnerable to flood-related transport disruptions, yet most monitoring frameworks evaluate performance only under normal conditions.

This project develops a reproducible spatial analytics pipeline to simulate how flood hazards degrade EMS response times in The Hague, Netherlands, and to identify populations disproportionately affected by service delays.

The resulting analysis supports climate adaptation planning, equitable service provision, and infrastructure resilience.

---

## Policy & Strategic Relevance

This work supports international and EU policy priorities:

- **SDG 3.d** — Strengthening capacity for health risk reduction  
- **SDG 11.b** — Integrated disaster risk management  
- **SDG 13** — Climate adaptation  
- **Sendai Framework** — Disaster risk reduction  
- **EU Climate Adaptation Strategy** — Resilient infrastructure and services  

---

## Case Study: Why The Hague?

The Hague presents an ideal test environment due to:

- Low elevation and high flood exposure  
- Complex polder and drainage systems  
- Dense urban fabric with mixed socioeconomic profiles  
- Presence of critical national and international institutions  
- Multimodal transport networks (roads, cycling infrastructure, tram corridors)  

### Local Climate Risks

- Coastal storm surge  
- Pluvial flooding from extreme rainfall  
- Drainage overload in low-lying neighborhoods  

### Analytical Value

The Hague enables demonstration of:

- Urban flood vulnerability modeling  
- Transport network fragility analysis  
- Climate-health equity assessment in a European context  

---

## Project Objectives

- Quantify EMS response time degradation under flood scenarios  
- Identify climate-induced service deserts  
- Assess inequitable impacts across vulnerable populations  
- Produce decision-ready indicators and maps for resilience planning  

---

## Methodological Overview

This project applies graph-based spatial network analysis to model EMS accessibility under baseline and flood conditions.

### Analytical Components

- Baseline travel-time modeling  
- Flood hazard integration  
- Network degradation via friction coefficients  
- Recalculation of accessibility metrics  
- Equity overlay using socio-demographic indicators  

---

## Technical Architecture

### Core R Packages

| Package | Purpose |
|--------|--------|
| `sf` | Spatial vector data handling |
| `sfnetworks` | Graph-based transport modeling |
| `tidygraph` | Graph manipulation backend |
| `osrm` | Travel-time matrices from OpenStreetMap |
| `targets` | Reproducible pipeline orchestration |
| `renv` | Dependency version control |
| `exactextractr` | Raster flood depth extraction |
| `ggplot2` / `tmap` | Static cartography |
| `eurostat` | EU socio-demographic data |

### Optional Extensions

- `openrouteservice` — advanced routing constraints  
- `leaflet` — interactive visualization  
- `shiny` — decision-support dashboards  

---

## Project Structure

Operational-Health-Gaps/
├── _targets.R              # Pipeline orchestration
├── R/
│   ├── utils.R             # CRS handling & helper functions
│   ├── network_ops.R       # Graph construction & pruning
│   ├── hazard_model.R      # Flood masking & decay functions
│   ├── routing.R           # Travel-time calculations
│   └── plotting.R          # Visualization functions
├── data/
│   ├── raw/                # Source datasets (read-only)
│   └── processed/          # Cleaned .rds files
├── output/
│   ├── maps/               # High-resolution exports
│   └── report.qmd          # Quarto policy brief
├── renv.lock               # Dependency lockfile
└── README.md               # Project documentation


---

## Data Sources

### Network & Geography

- OpenStreetMap road network (via `osmextract` or `osrm`)  
- Centraal Bureau voor de Statistiek (CBS) municipal boundaries  
- EMS station locations (regional health services)  
- 3D BAG building footprints (Kadaster Netherlands)  

### Climate Hazard Data

- Copernicus Emergency Management Service flood layers  
- Global Flood Awareness System (GloFAS)  
- Dutch water board flood scenarios (e.g., Hoogheemraadschap Delfland)  

### Social Determinants of Health

- Population density (CBS)  
- Age distribution (CBS)  
- Income and deprivation indices (CBS / Eurostat)  
- Disability prevalence (Eurostat)  

---

## Modeling Workflow

### 1. Baseline EMS Accessibility

Compute travel times from EMS hubs to residential areas under normal conditions.

**Outputs**

- Travel-time matrix  
- Baseline accessibility surface  

---

### 2. Network Graph Construction

Convert road network into a directed graph.

**Nodes:** intersections  
**Edges:** road segments with attributes:

- length  
- speed  
- travel time  
- flood_risk_coefficient  

---

### 3. Flood Hazard Integration

Identify road segments exposed to flooding using:

- Raster flood depth extraction (`exactextractr`)  
- Spatial joins for hazard polygons  

---

### 4. Network Degradation Model

Flood impacts are modeled using friction coefficients:

| Flood Depth | Network Effect |
|------------|---------------|
| 0–10 cm | Speed reduced by 30% |
| 10–30 cm | Speed reduced by 80% |
| >30 cm | Road impassable |

This approach models partial usability and congestion rather than binary failure.

---

### 5. Recalculation of EMS Response Times

Accessibility is recalculated on the degraded network.

**Operational Gap**

Flood Response Time − Baseline Response Time


---

### 6. Identification of Service Deserts

**Thresholds**

- Clinical target: ≤ 8 minutes  
- Severe degradation: > 200% increase  

**Outputs**

- Delay polygons  
- Priority intervention zones  

---

### 7. Equity & Vulnerability Analysis

Service gaps are overlaid with socio-demographic indicators to assess disproportionate impacts.

**Example Insight**

Flooding increases EMS response times by over 200% in low-income, elderly-dense neighborhoods.

---

## Key Indicators

### Operational Metrics

- Average EMS delay increase  
- Percentage of population beyond 8-minute threshold  
- Number of isolated neighborhoods  

### Equity Metrics

- Delay disparity by income quintile  
- Exposure of elderly and disabled populations  

### Resilience Metrics

- Critical road failure points  
- Network redundancy score  

---

## Reproducibility & Engineering Practices

This project follows professional reproducibility standards:

- `{targets}` pipeline for workflow orchestration  
- `{renv}` for dependency version locking  
- Modular function design  
- Documented code via roxygen2  
- CI checks via GitHub Actions *(planned)*  

---

## MVP Scope (Minimum Viable Project)

To ensure timely completion and a strong portfolio deliverable, the initial MVP will focus on:

**Geographic Scope:** The Hague municipal boundary only  
**Hazard Scenario:** Single pluvial flood scenario (moderate rainfall event)  
**Network:** Primary and secondary road network only (no cycling or tram layers)  
**Accessibility Analysis:** Baseline vs. flooded travel times from EMS stations to residential centroids  
**Outputs:**  

- 1 baseline accessibility map  
- 1 flood scenario accessibility map  
- 1 delay hotspot map  
- Brief Quarto policy summary  

**Success Criteria:**  

- Fully reproducible pipeline runs end-to-end  
- Clear demonstration of climate impact on EMS accessibility  
- Maps suitable for inclusion in portfolio & LinkedIn  

---

## Known Limitations

- Flood hazard resolution may not match road network scale  
- OSRM API limits for large routing requests  
- Static traffic assumptions (no time-of-day variation)  
- Socio-demographic data aggregation constraints  

---

## Future Enhancements

**Advanced Modeling**

- Monte Carlo flood scenarios  
- Multi-hazard modeling (heat + flood)  
- Time-of-day traffic variation  
- Ambulance demand modeling  

**Netherlands-Specific Extensions**

- Cycling network disruption analysis  
- Polder failure scenarios  
- Integration with Dutch water board risk models  

---

## Project Status

**Stage:** Design & scoping  

**Next Steps**

1. Acquire The Hague datasets  
2. Build baseline routing model  
3. Implement flood decay model  
4. Produce first accessibility map  

---

## Portfolio Purpose

This repository demonstrates the ability to:

- Design climate resilience analytics for urban systems  
- Build reproducible, policy-relevant workflows  
- Integrate spatial modeling with equity analysis  
- Communicate insights for decision-making  

---

## License

To be determined.

---

## Author

**Brianna Cole**  
Spatial Analytics | Climate Resilience | Health Equity  

---

## Suggested Citation (Future)

Cole, B. (2026). *Climate Stress Testing of Emergency Response Networks: Case Study of The Hague.* GitHub repository.
