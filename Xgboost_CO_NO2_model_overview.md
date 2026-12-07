# Hourly ground-level NO2 from the TEMPO satellite

A machine-learning model that estimates **hourly nitrogen dioxide (NO2) at ground level** across Colorado from satellite, weather and geospatial data, with no ground sensor needed at the place being estimated.

<!-- Image paths: every figure below uses the placeholder folder FIGURE_PATH. Replace FIGURE_PATH with the real folder
     (find and replace, 10 occurrences). The file names are the ones the notebook saves in figures/overview_v8/. -->

<p align="center">
  <img class="fig" src="FIGURE_PATH/predicted_no2_grid_ensemble_v8.png" alt="Map of predicted mean ground-level NO2 over Colorado on a 0.1 degree grid, with AQS monitor means as circles and a panel of accuracy statistics" width="100%">
  <br><em>Figure 1. Predicted ground-level NO2 over Colorado, averaged over 323 days of 2024. Circles are the EPA ground monitors on the same colour scale. The panel on the right lists the accuracy checks against those monitors.</em>
</p>

| | |
|---|---|
| **What it predicts** | Ground-level NO2 in µg/m³, one value per place and daylight hour |
| **Inputs** | TEMPO NO2 column, ERA5 weather, time, roads, night time lights |
| **Trained and checked against** | 59 EPA AQS ground monitors in Colorado, Utah, New Mexico and Wyoming, 2024 |
| **Accuracy at monitors it never saw** | R² 0.70, mean absolute error 3.4 µg/m³ |
| **Accuracy in a state it never saw** | R² 0.57, mean absolute error 4.1 µg/m³ |

## Contents

1. [The science question](#1-the-science-question)
2. [The data](#2-the-data)
3. [The model in brief](#3-the-model-in-brief)
4. [How well it works](#4-how-well-it-works)
5. [Roadmap of model versions](#5-roadmap-of-model-versions)
6. [Limits](#6-limits)
7. [Sources](#7-sources)

---

## 1. The science question

**Can hourly ground-level NO2 be estimated where there is no ground monitor, using a satellite that only sees the whole column of air?**

NO2 is a regulated air pollutant that comes mostly from burning fuel: traffic, power plants, industry, and oil and gas operations. What matters for health is the concentration people breathe at the ground. That is measured by EPA ground monitors, and there are few of them. Colorado has 18 NO2 monitors in this study, most of them along the Front Range. Large parts of the state have none.

<p align="center">
  <img class="fig" src="FIGURE_PATH/model_bounding_box.png" alt="Street map showing the bounding box of the study area around Colorado" width="48%">
  <img class="fig" src="FIGURE_PATH/aqs_monitors.png" alt="Map of the 59 AQS NO2 monitors in four states, coloured by mean NO2, with the Colorado map area as a dashed box" width="48%">
  <br><em>Figure 2. Left: the area the model is mapped over. Right: the 59 ground monitors used to train and check the model, coloured by their mean NO2. The dashed box is the map area.</em>
</p>

NASA's TEMPO instrument, launched in 2023, changes what is possible. It sits in geostationary orbit and scans North America about once an hour in daylight, at a resolution of a few kilometres. But TEMPO measures the **column**: the total NO2 between the ground and the top of the troposphere. The same column can mean very different ground concentrations:

- On a still winter morning the air near the ground is trapped in a shallow layer, and the NO2 is concentrated where people breathe.
- On a windy summer afternoon the same amount of NO2 is mixed through a layer one or two kilometres deep, and the ground value is low.

A satellite pixel also cannot see sources smaller than itself, such as a monitor 50 m from an interstate.

So the question becomes a modelling one: given the column, the weather that controls how it is mixed, and a description of the sources nearby, how well can the ground value be recovered, and how well does that carry to places with no monitor?

---

## 2. The data

Everything is for 2024. The ground monitors are used only as the training target and as the truth for checking. No ground reading is an input.

| Data | Source | Role |
|---|---|---|
| Hourly ground NO2 | EPA Air Quality System (AQS) monitors | Target and validation |
| NO2 tropospheric column, cloud fraction, uncertainty | NASA TEMPO, through EPA's RSIG service | How much NO2 is overhead |
| Boundary layer height, wind, temperature, humidity, heat fluxes, cloud, sunlight | ERA5 reanalysis (ECMWF) | How the column is mixed between the ground and the air above |
| Primary and secondary roads | US Census TIGER/Line 2024 | Sources too small for a satellite pixel |
| Night time lights | NASA Black Marble (VIIRS) 2024 annual composite | Where people and activity are |

<p align="center">
  <img class="fig" src="FIGURE_PATH/tempo_column.png" alt="Map of the mean TEMPO tropospheric NO2 column over Colorado" width="48%">
  <img class="fig" src="FIGURE_PATH/era5_example.png" alt="Map of annual mean ERA5 2 metre temperature over Colorado on its 0.25 degree grid" width="48%">
  <br><em>Figure 3. Left: the mean TEMPO NO2 column on the map grid. Right: one ERA5 weather variable (2 m temperature) on its native grid, which is much coarser than the satellite.</em>
</p>

<p align="center">
  <img class="fig" src="FIGURE_PATH/roads.png" alt="Map of interstates and highways in Colorado" width="60%">
  <br><em>Figure 4. Interstates and highways, the source of the model's road inputs.</em>
</p>

A training row is one monitor in one hour: the AQS reading, paired with the nearest TEMPO pixel within 10 km in the same hour, plus the weather, time, road and night-light values for that place. There are 115,660 such rows.

---

## 3. The model in brief

The model is an **ensemble of four XGBoost models whose predictions are averaged**. XGBoost builds many small decision trees one after another, each one correcting the errors left by the trees before it.

| Member | Inputs beyond the shared ones | Predicts |
|---|---|---|
| ERA5 linear | surface pressure, night lights | NO2 |
| ERA5 log | surface pressure, night lights | log(1 + NO2), converted back |
| road linear | roads | NO2 |
| road log | roads, night lights | log(1 + NO2), converted back |

- **Shared inputs (38):** the TEMPO column (nearest pixel, means within 5 and 12 km, earlier hours, the day's mean), its cloud fraction and uncertainty, the ERA5 weather now and over the previous three hours, and the hour, month and day of week.
- **Why four members:** the two "linear" members fit high-pollution hours better and the two "log" members fit clean hours better. The ERA5 and road members describe a place in different ways, so they make different mistakes, and averaging cancels part of them.
- **Direction rule:** more night light or more road nearby can only raise the prediction, and more distance to a road can only lower it. With only 59 monitors, this stops the trees from using those fixed values as a label for one particular monitor.
- **Size:** 1,500 trees per member, up to 8 questions deep.

<p align="center">
  <img class="fig" src="FIGURE_PATH/xgboost_inner_workings.png" alt="Four panels: the top of the first decision tree, the 15 most used inputs, leaf sizes by tree number, and three example predictions building up as trees are added" width="100%">
  <br><em>Figure 5. Inside one member (road linear). (a) The first questions of the first tree. (b) The inputs its trees rely on most. (c) Later trees make smaller corrections. (d) Three example hours: the prediction builds up as trees are added.</em>
</p>

**How it is tested.** A model like this can memorise a monitor, so it is never scored on a monitor it trained on. Two tests are used, both against the AQS readings:

- **Monitors held out:** the 59 monitors are split into 10 groups, and each group is predicted by a model trained on the other nine.
- **State held out:** every monitor in one state is removed from training, and that state is then predicted. This is the harder test of whether the model carries to a new region.

---

## 4. How well it works

<p align="center">
  <img class="fig" src="FIGURE_PATH/best_model_overall_stats.png" alt="Table of accuracy statistics for all monitors, Colorado monitors and the state-held-out test" width="100%">
  <br><em>Figure 6. Accuracy against AQS ground monitors that were held out of training.</em>
</p>

| Test against AQS | R² | Mean absolute error | Bias |
|---|---|---|---|
| Monitors held out, all 59 | 0.70 | 3.39 µg/m³ | −0.66 |
| Monitors held out, Colorado only | 0.71 | 4.26 µg/m³ | −1.23 |
| Whole state held out | 0.57 | 4.13 µg/m³ | −0.20 |

For scale, the mean reading at the monitors is 8.9 µg/m³.

<p align="center">
  <img class="fig" src="FIGURE_PATH/best_model_checks.png" alt="Three panels: hourly predicted against observed NO2, predicted against observed monitor means by state, and the bias at each Colorado monitor" width="100%">
  <br><em>Figure 7. Left: every held-out hour, predicted against observed. Middle: each monitor's mean, predicted against observed. Right: the bias at each Colorado monitor.</em>
</p>

What the checks show:

- **It follows the hours.** At a typical monitor the hour-to-hour correlation with the ground reading is 0.75.
- **It ranks places well.** Monitor means are reproduced with R² 0.74, and 0.81 within Colorado.
- **It is slightly low overall.** When the model predicts about 30 µg/m³, the monitors read about 32 on average.
- **The highest hours are missed.** The top tenth of observed hours is under-predicted by 9.5 µg/m³. These are mostly hours the inputs give no warning of.
- **Two monitors stand out.** One Denver monitor 50 m from an interstate is under-predicted by 15 µg/m³, and one New Mexico monitor is not captured at all.

<p align="center">
  <img class="fig" src="FIGURE_PATH/predicted_no2_grid_ensemble_v8_seasons.png" alt="Four small maps of predicted ground NO2 over Colorado for winter, spring, summer and fall" width="100%">
  <br><em>Figure 8. The same map by season. Ground NO2 is highest in the colder months, when the air near the ground mixes less.</em>
</p>

On the map (Figure 1), the cities along the Front Range, Grand Junction and Pueblo stand out, and the interstates show as faint lines of higher values. Most of the state is predicted between 1.5 and 2.5 µg/m³.

---

## 5. Roadmap of model versions

The project began as a two-stage design taken from two papers on the GEMS satellite over China (Ahmad et al., 2024): first predict an "NO2 mixing height" from weather, then use it to convert the column to a ground value. That stage turned out to be weak here, and predicting ground NO2 directly did as well. Each later step was kept only if it improved the held-out scores.

Solid arrows are the line that led to the current model. Dashed arrows are trials that were not adopted. "R²" is for held-out monitors and "states" for held-out states. The first three boxes were scored on Colorado monitors only, so their numbers are not comparable with the later ones.

```mermaid
flowchart TD
    A["Two-stage mixing-height model<br/>weather stations<br/>Colorado only · R² 0.586"]
    B["ERA5 baseline<br/>direct model, no mixing-height stage<br/>Colorado only · R² 0.586"]
    C["+ road inputs<br/>Colorado only · R² 0.678"]
    D["More monitors<br/>59 monitors in four states<br/>R² 0.549"]
    E["Ensemble v1<br/>ERA5 member + road member, averaged<br/>R² 0.612"]
    F["Ensemble v2<br/>+ log members, hourly inputs,<br/>cleaner column, TEMPO quality<br/>R² 0.660"]
    G["Tuned v2<br/>depth 8, 1,500 trees<br/>R² 0.677 · states 0.476"]
    H["v7<br/>+ night lights in all four members<br/>R² 0.682 · states 0.509"]
    I["v7 balanced<br/>night lights taken out of road linear<br/>R² 0.691 · states 0.510"]
    J["v8 (current)<br/>two night-light radii + direction rule<br/>R² 0.703 · states 0.572"]
    T3["v3: also train on clean hours<br/>not adopted"]
    T4["v4: population inputs<br/>kept as a candidate only"]
    T5["v5: extra weight on high hours<br/>not adopted"]
    T6["v6: traffic and NOx sources<br/>not adopted"]
    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
    G -.-> T3
    G -.-> T4
    T4 -.-> T5
    G -.-> T6
```

| Version | What changed | R², monitors held out | R², state held out |
|---|---|---|---|
| Ensemble v1 | ERA5 member and road member, averaged | 0.612 | 0.438 |
| Ensemble v2 | Log-target members, hourly weather history, cleaner column, TEMPO quality fields | 0.660 | 0.482 |
| Tuned v2 | Deeper trees, more of them | 0.677 | 0.476 |
| v7 | Night time lights added | 0.682 | 0.509 |
| v7 balanced | Night lights removed from one member so the members differ more | 0.691 | 0.510 |
| **v8 (current)** | **Two night-light radii instead of four, and the direction rule** | **0.703** | **0.572** |

What the trials that were not adopted taught:

- **Population, traffic counts and NOx source inventories** helped the model carry to an unseen state but cost accuracy where monitors exist. Night lights were the first site input to help both.
- **Weighting high hours more** did not fix the peaks. They are missing information, not missing emphasis.
- **Training on very clean hours as well** changed little.

---

## 6. Limits

- **Daylight only.** TEMPO measures in sunlight, so there are no night-time values, and the map is a daytime mean.
- **One year, one region.** Trained on 2024 in four states of the interior West.
- **Weaker away from monitors.** R² falls from 0.70 to 0.57 when a whole state is held out, and Wyoming and New Mexico are predicted less well than Colorado and Utah.
- **Peaks are under-predicted**, and the hour-to-hour misses are the largest part of the error.
- **Very clean hours are over-predicted** by about 1.5 to 2 µg/m³, because hours below 1 µg/m³ were left out of training.
- **Brightness is not emissions.** A dark source, such as an oil and gas field, reads low on the map.
- **No monitors on the eastern plains**, so that part of the map is untested.
- **The map check at monitors is not independent,** because the final model was trained on those monitors. The held-out scores above are the accuracy estimate.

---

## 7. Sources

- EPA Air Quality System (AQS) hourly NO2, and EPA Remote Sensing Information Gateway (RSIG) for TEMPO access
- NASA TEMPO Level 2 tropospheric NO2
- ERA5 hourly reanalysis on single levels, Copernicus Climate Change Service
- US Census Bureau TIGER/Line 2024 primary and secondary roads
- NASA Black Marble VNP46A4 annual night time lights, 2024
- Ahmad et al. (2024), *Atmospheric Chemistry and Physics* 24, 9645–9665, and Ahmad et al. (2024), *Chemosphere* 346, 140615: the two-stage design the project started from

<!-- JavaScript: runs on a website (for example GitHub Pages). GitHub's own README viewer removes scripts, and the page still
     reads correctly there: figures are laid out with plain HTML and the flowchart is drawn by GitHub itself.
     1. Click a figure to see it full size (click again or press Escape to close).
     2. Draw the flowchart on sites that do not draw Mermaid diagrams themselves. -->
<script>
document.addEventListener('DOMContentLoaded', function () {
  // 1. click-to-enlarge for every figure
  var overlay = document.createElement('div');
  overlay.style.cssText = 'display:none;position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,0.88);' +
                          'z-index:9999;cursor:zoom-out;align-items:center;justify-content:center;padding:2vh 2vw;box-sizing:border-box';
  var big = document.createElement('img');
  big.style.cssText = 'max-width:100%;max-height:100%;background:#fff;border-radius:4px';
  overlay.appendChild(big);
  document.body.appendChild(overlay);
  function close() { overlay.style.display = 'none'; }
  overlay.addEventListener('click', close);
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') close(); });
  document.querySelectorAll('img.fig').forEach(function (img) {
    img.style.cursor = 'zoom-in';
    img.loading = 'lazy';
    img.addEventListener('click', function () { big.src = img.src; big.alt = img.alt; overlay.style.display = 'flex'; });
  });

  // 2. the roadmap flowchart, where the site left it as a code block
  var blocks = document.querySelectorAll('pre > code.language-mermaid');
  if (!blocks.length) return;
  var s = document.createElement('script');
  s.src = 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js';
  s.onload = function () {
    blocks.forEach(function (code) {
      var div = document.createElement('div');
      div.className = 'mermaid';
      div.textContent = code.textContent;
      code.parentNode.replaceWith(div);
    });
    mermaid.initialize({ startOnLoad: false });
    mermaid.run({ querySelector: '.mermaid' });
  };
  document.head.appendChild(s);
});
</script>
