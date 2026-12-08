---
layout: default
---

# Bird Sightings Before and After the Colossus 2 Data Center (Memphis, TN / Southaven, MS)
(link to repo for notebooks and data: <https://github.com/davidcwilcoxbuffs/GBIF_Bird_analysis_datacenters>)

---

## Introduction

### Background
Colossus 2 is a large AI data center at 5420 Tulane Rd in south Memphis, Tennessee. MZX Tech (a SpaceXAI subsidiary) bought the turbine site in July 2025, and by September 2025, Colossus 2 was reported to be running on seven turbines (SpaceXAI, <https://spacexsi.com/colossus>).

Gas turbines and data centers run around the clock and add chronic noise and artificial night-time light to the landscape. Both are well-documented impacts on bird populations:
- In areas near compressor stations, Bayne et al. (2008) found songbird densities about one-third lower than at quiet sites.
- In New Mexico, Francis et al. (2009) showed that noise changes which species live near the source. Some species left, while others that nest near the noise did better because their nest predators avoided it. This raises further questions about population trends in areas near data centers. 
- Shannon et al. (2016) reviewed two decades of noise research and found birds are among the most studied groups, with effects ranging from changed songs and lower abundance to breeding success.
- Longcore and Rich (2004) describe how artificial light at night disorients migrating birds and changes foraging and timing.

All of these impacts could arise in areas where data centers, especially ones as large as Colossus 2, are implemented and continue operating. 

### Motivation
Did bird sightings around Colossus 2 change after the data center began operating in mid-2025, and did the near zone change differently from the surrounding area?

The only bird data with enough records for a site this new is community science (volunteer birdwatchers, i.e., eBird data). That data comes with a known caveat: in many ways, it measures where and how often people go birding as much as it measures the birds (Sullivan et al. 2009; Johnston et al. 2021). This project tests for a change and then checks how much of the signal is just birding effort.

---

## Methods

1. **Study area.** Two square zones were drawn centered on Colossus 2:
   - **Near (impact) zone:** a 24 km × 24 km square (576 km²) that contains both Colossus 2 and the turbine plant.
   - **Control zone:** the square ring from 12 km to 20 km out (1,024 km²).

The two zones have different areas, so all counts are reported per 100 km². The study period is January 2023 to December 2025, with the data center start set at **1 July 2025**.
2. **Bird data.** All bird (class Aves) occurrences within the 40 km × 40 km box were downloaded from GBIF using its Python API. Each record is one sighting. The analysis stops in December 2025 because eBird publishes to GBIF once a year.
3. **Trends.** Ordinary least squares (OLS) regressions of weekly sightings per 100 km² on time were fit separately for each zone over three temporal windows: the whole record, before operations (Jan 2023 to Jun 2025) and after operations (Jul to Dec 2025). The control zone shows what would have happened without the data center. 
4. **Record sources and birding effort.**
   - Records were split by GBIF *basis of record*: human sightings versus tracking devices or sensors. A direct GBIF search confirmed that no tracking-device bird records exist in the box.
   - Birding effort was then measured as birding visits.
   - Weekly sightings were regressed on weekly visits in each zone to measure how much of the sighting count is explained by effort alone. 

---

## Results

### Study area: Colossus 2, the turbine plant and the bird zones
<div style="display: flex;">
  <div style="max-width: 100%; width: 800px;">
  <iframe src="./img/birds_01_buffer_zone_map.html" width="800" height="700" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

The orange square is the near (impact) zone and the blue ring is the control zone. The dashed outline is the 40 km box used for the GBIF download. Between 2023 and 2025 the near zone had 73,146 sightings and the control zone 254,028.

---

### Weekly bird sightings, 2023–2025
<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_02_sightings_timeseries.html" width="950" height="500" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

### Monthly bird sightings, 2023–2025
<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_02b_sightings_timeseries_monthly.html" width="950" height="500" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

Both zones follow the same seasonal cycle. Sightings peak during spring migration (April–May), stay high through winter in the control zone, and drop in summer. The red dashed line marks July 2025, the start of data center implementation. After it, near-zone sightings in October–November 2025 show a decline when compared to control zone sightings. However, this may be a continuance of seasonal effects rather than attributable to the data center implementation. 

---

### OLS trends: whole record, before and after operations
<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_03_sightings_ols_trend.html" width="950" height="500" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_04_ols_trend_before.html" width="950" height="500" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_05_ols_trend_after.html" width="950" height="500" frameborder="0" style="display: block;"></iframe>
  </div>
</div>


Over the whole record neither zone has a significant trend. Before operations, sightings rose slowly in both zones. After operations, the near zone declined while the control zone rose. On its own, that looks like the pattern a data center-driven disturbance could produce. However, a longer time-series is needed to confirm that trend, and rule out the impacts of usual seasonal cycles. 

---

### Where the data come from: human sightings vs. tracking devices
<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_04_record_sources.html" width="950" height="550" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

**Every one of the 329,944 records in the box is a human sighting.** eBird checklists make up about 97% of the data. A direct GBIF search found **0 tracking-device (GPS, telemetry or acoustic) bird records** in the box, so there is no independent, effort-free data to check against.

This means the data is driven by birders in the area, not necessarily **actual bird populations** independently. 

---

### Sightings track birding effort
<div style="display: flex;">
  <div style="max-width: 100%; width: 950px;">
  <iframe src="./img/birds_04b_sightings_vs_visits.html" width="950" height="550" frameborder="0" style="display: block;"></iframe>
  </div>
</div>

Each point is one week in one zone. Birding visits alone explain the overwhelming majority of data points. Each extra visit adds roughly one checklist's worth of species, about 28 sightings per visit in the near zone and 18 in the control zone. Weeks with many sightings are mainly weeks when many people went birding. This further shows how much the dataset is driven by birder effort. 

---

## Discussion and Interpretation

**The after-period trends are not good enough evidence of a data-center effect, and will need to be expanded upon in a more robust study.**

- **Season.** The after window covers only 27 weeks, July to December. A straight line through those months is shaped by summer lows and the fall build-up, not directly by the data center. Both before trends were positive, but the before and after slopes don't measure the same seasons. This likely skews whatever trends are drawn from this analysis. 
- **Effort.** Sightings track birding visits very closely (R² ≈ 0.83–0.85). A change in where birders go, such as a popular birding hotspot getting noisier or more crowded, can produce a "decline" with no change in bird populations. Sullivan et al. (2009) describe eBird as a semi-structured network whose data reflect observer behavior. Johnston et al. (2021) and Kelling et al. (2019) show that analyses must account for effort before drawing ecological conclusions. The GBIF copy of eBird leaves those fields out, so this analysis can only approximate effort and situational evidence regarding sighting decline. 
- **Short after period and no replication.** One impact site with six months of after data is the setting where Stewart-Oaten et al. (1986) warn that natural year-to-year differences between sites can be mistaken for an impact. Several years of after data, or several control sites, are needed. Here, we only have a few months, which is not nearly enough to cement any seen trends. 

**Next steps.**
- Wait for GBIF to receive and publish 2026 EBird data. Recreate analysis on a longer timescale. 
- Extend the after period to at least a full year, so the before and after windows cover the same seasons.
- Compare noise-sensitive and noise-tolerant species, and measure distance to the turbines and data center directly per observation rather than using a single near/control split. 

**Conclusion.** Community science data show no clear change in bird sightings attributable to Colossus 2 so far. Because almost all records come from birders, these datasets currently say more about **birdwatching activity** than about bird populations around the data center. However, given the studied impact of noise and light pollution leading to possible declines in bird populations. A similar, more extended analysis could be impactful regarding the ecological implications of data center implementation, once that data becomes available. 

---

## References

Bayne, E. M., Habib, L., & Boutin, S. (2008). Impacts of chronic anthropogenic noise from energy-sector activity on abundance of songbirds in the boreal forest. *Conservation Biology*, 22(5), 1186–1193. <https://doi.org/10.1111/j.1523-1739.2008.00973.x>

Francis, C. D., Ortega, C. P., & Cruz, A. (2009). Noise pollution changes avian communities and species interactions. *Current Biology*, 19(16), 1415–1419. <https://doi.org/10.1016/j.cub.2009.06.052>

Johnston, A., Hochachka, W. M., Strimas-Mackey, M. E., Ruiz Gutierrez, V., Robinson, O. J., Miller, E. T., Auer, T., Kelling, S. T., & Fink, D. (2021). Analytical guidelines to increase the value of community science data: An example using eBird data to estimate species distributions. *Diversity and Distributions*, 27(7), 1265–1277. <https://doi.org/10.1111/ddi.13271>

Kelling, S., Johnston, A., Bonn, A., Fink, D., Ruiz-Gutierrez, V., Bonney, R., Fernandez, M., Hochachka, W. M., Julliard, R., Kraemer, R., & Guralnick, R. (2019). Using semistructured surveys to improve citizen science data for monitoring biodiversity. *BioScience*, 69(3), 170–179. <https://doi.org/10.1093/biosci/biz010>

Longcore, T., & Rich, C. (2004). Ecological light pollution. *Frontiers in Ecology and the Environment*, 2(4), 191–198. <https://doi.org/10.1890/1540-9295(2004)002[0191:ELP]2.0.CO;2>

Shannon, G., McKenna, M. F., Angeloni, L. M., Crooks, K. R., Fristrup, K. M., Brown, E., Warner, K. A., Nelson, M. D., White, C., Briggs, J., McFarland, S., & Wittemyer, G. (2016). A synthesis of two decades of research documenting the effects of noise on wildlife. *Biological Reviews*, 91(4), 982–1005. <https://doi.org/10.1111/brv.12207>

Stewart-Oaten, A., Murdoch, W. W., & Parker, K. R. (1986). Environmental impact assessment: "Pseudoreplication" in time? *Ecology*, 67(4), 929–940. <https://doi.org/10.2307/1939815>

Sullivan, B. L., Wood, C. L., Iliff, M. J., Bonney, R. E., Fink, D., & Kelling, S. (2009). eBird: A citizen-based bird observation network in the biological sciences. *Biological Conservation*, 142(10), 2282–2292. <https://doi.org/10.1016/j.biocon.2009.05.006>

### Data
GBIF.org (2 December 2026). GBIF Occurrence Download. <https://doi.org/10.15468/dl.v2xpvw>
