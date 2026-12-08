--- 
layout: default
---

# Hourly ground-level NO2 from the TEMPO satellite: the standalone model

A single machine-learning model that estimates **hourly nitrogen dioxide (NO2) at ground level** across Colorado from satellite, weather and geospatial data, with no ground sensor needed at the place being estimated. It is the one-model counterpart of the four-model ensemble (v8), built to see how much of the ensemble's skill a single model can keep.

<!-- Image paths: figures that are the same as on the ensemble page point to ./img/ (5 files, already there).
     Figures specific to the standalone point to ./img/standalone/ (6 files). The file names are the ones the notebook
     NO2_overview_maps_standalone.ipynb saves in figures/standalone_figures/. -->

<p align="center">
  <img class="fig" src="./img/standalone/predicted_no2_grid_standalone_sqrt.png" alt="Map of predicted mean ground-level NO2 over Colorado on a 0.1 degree grid from the standalone model, with AQS monitor means as circles and a panel of accuracy statistics" width="100%">
  <br><em>Figure 1. Predicted ground-level NO2 over Colorado from the standalone model, averaged over 323 days of 2024. Circles are the EPA ground monitors on the same colour scale. The panel on the right lists the accuracy checks against those monitors.</em>
</p>

| | |
|---|---|
| **What it predicts** | Ground-level NO2 in µg/m³, one value per place and daylight hour |
| **Inputs** | TEMPO NO2 column, ERA5 weather, time, roads, night time lights |
| **Trained and checked against** | 59 EPA AQS ground monitors in Colorado, Utah, New Mexico and Wyoming, 2024 |
| **Accuracy at monitors it never saw** | R² 0.71, mean absolute error 3.4 µg/m³ |
| **Accuracy in a state it never saw** | R² 0.52, mean absolute error 4.5 µg/m³ |
| **Compared with the ensemble** | Equal at unseen monitors (0.71 against 0.70), weaker in an unseen state (0.52 against 0.57) |

## Contents

1. [The science question](#1-the-science-question)
2. [The data](#2-the-data)
3. [The model in brief](#3-the-model-in-brief)
4. [How well it works](#4-how-well-it-works)
5. [Standalone against the ensemble](#5-standalone-against-the-ensemble)
6. [Limits](#6-limits)
7. [Sources](#7-sources)

---

## 1. The science question

**Can hourly ground-level NO2 be estimated where there is no ground monitor, using a satellite that only sees the whole column of air? And can one model do it as well as four?**

NO2 is a regulated air pollutant that comes mostly from burning fuel: traffic, power plants, industry, and oil and gas operations. What matters for health is the concentration people breathe at the ground. That is measured by EPA ground monitors, which are sparse and tend to be in highly populated areas. Colorado has 18 NO2 monitors in this study, most of them along the Front Range, and most of the rest of the state has none.

<p align="center">
  <img class="fig" src="./img/model_bounding_box.png" alt="Street map showing the bounding box of the study area around Colorado" width="48%">
  <img class="fig" src="./img/aqs_monitors.png" alt="Map of the 59 AQS NO2 monitors in four states, coloured by mean NO2, with the Colorado map area as a dashed box" width="48%">
  <br><em>Figure 2. Left: the area the model is mapped over. Right: the 59 ground monitors used to train and check the model, coloured by their mean NO2. The dashed box is the map area.</em>
</p>

NASA's TEMPO instrument, launched in 2023 in geostationary orbit, scans North America about once an hour in daylight, at a resolution of a few kilometers. But TEMPO measures the **column**: the total NO2 between the ground and the top of the troposphere. The same column can mean very different ground concentrations:

- On a winter morning the air near the ground is trapped in a shallow layer, and the NO2 is concentrated where people breathe.
- On a windy summer day the same amount of NO2 is mixed through a layer one or two kilometres deep, and the ground value is low.

The current best model for this question is an ensemble of four models whose predictions are averaged. An ensemble is harder to explain, slower to run and four times the files. This page describes the best single model found so far and where it does and does not match the ensemble.

---

## 2. The data

The data are the same as for the ensemble. Everything is for 2024. The ground monitors are used only as the training target and as the truth for checking. No ground reading is an input.

| Data | Source | Role |
|---|---|---|
| Hourly ground NO2 | EPA Air Quality System (AQS) monitors | Target and validation |
| NO2 tropospheric column, cloud fraction, uncertainty | NASA TEMPO, through EPA's RSIG service | How much NO2 is overhead |
| Boundary layer height, wind, temperature, humidity, pressure, heat fluxes, cloud, sunlight | ERA5 reanalysis (ECMWF) | How the column is mixed between the ground and the air above |
| Primary and secondary roads | US Census TIGER/Line 2024 | Where traffic borne pollution is happening |
| Night time lights | NASA Black Marble (VIIRS) 2024 annual composite | Where people and activity are |

<p align="center">
  <img class="fig" src="./img/tempo_column.png" alt="Map of the mean TEMPO tropospheric NO2 column over Colorado" width="48%">
  <img class="fig" src="./img/era5_example.png" alt="Map of annual mean ERA5 2 meter temperature over Colorado on its 0.25 degree grid" width="48%">
  <br><em>Figure 3. Left: the mean TEMPO NO2 column on the map grid. Right: one ERA5 weather variable (2 m temperature) on its native grid, which is much coarser than the satellite.</em>
</p>

<p align="center">
  <img class="fig" src="./img/roads.png" alt="Map of interstates and highways in Colorado" width="60%">
  <br><em>Figure 4. Interstates and highways, the source of the model's road inputs.</em>
</p>

A training row is one monitor in one hour: the AQS reading, paired with the nearest TEMPO pixel within 10 km in the same hour, plus the weather, time, road and night-light values for that place. There are 115,660 such rows, the same rows the ensemble is trained on.

---

## 3. The model in brief

The model is **one XGBoost model that sees every input at once**. XGBoost builds many small decision trees one after another, each one correcting the errors left by the trees before it.

The ensemble gets its skill from mixing: two kinds of target (NO2 and its logarithm) and two sets of inputs (weather-only and road-based). The standalone replaces each kind of mixing with a single setting:

| What the ensemble mixes | What the standalone does instead |
|---|---|
| "Linear" members that fit high-pollution hours and "log" members that fit clean hours | Predicts the **square root** of NO2, which sits between the two |
| ERA5 members and road members that describe a place in different ways | Uses **all 45 inputs**, and each tree is built from a random half of them |
| Four models of 1,500 trees, averaged | One model of 1,500 trees |

- **Inputs (45):** the 38 inputs every ensemble member shares (the TEMPO column as the nearest pixel, means within 5 and 12 km, earlier hours and the day's mean; its cloud fraction and uncertainty; the ERA5 weather now and over the previous three hours; the hour, month and day of week), plus surface pressure, night lights within 2 and 10 km, and four road inputs (road length within 1 and 5 km, distance to the nearest interstate and to the nearest highway).
- **Square-root target:** the model is trained on the square root of the AQS reading and its output is squared to give µg/m³. Of the three targets tried, it was the best on both tests.
- **Direction rule:** more night light or more road nearby can only raise the prediction, and more distance to a road can only lower it. With only 59 monitors, this stops the trees from using those fixed values as a label for one particular monitor.
- **Size:** 1,500 trees, up to 8 questions deep. The settings other than the target and the share of inputs per tree are the ensemble's.

<p align="center">
  <img class="fig" src="./img/standalone/xgboost_inner_workings_3figs.png" alt="Three panels: the top of the first decision tree, the 15 most used inputs, and leaf sizes by tree number" width="100%">
  <br><em>Figure 5. Inside the standalone model. (a) The first questions of the first tree. (b) The inputs its trees rely on most: road length within 5 km, the TEMPO column, night lights and the boundary layer height. The six fixed site inputs together account for about 30% of the error reduction. (c) Later trees make smaller corrections.</em>
</p>

**How it is tested.** A model like this can memorize a monitor, so it is never scored on a monitor it trained on. Two tests are used, both against the AQS readings, with the same monitor groups as the ensemble:

- **Monitors held out:** the 59 monitors are split into 10 groups, and each group is predicted by a model trained on the other nine.
- **State held out:** every monitor in one state is removed from training, and that state is then predicted. This is the harder test of whether the model carries to a new region.

---

## 4. How well it works

<p align="center">
  <img class="fig" src="./img/standalone/best_model_overall_stats.png" alt="Table of accuracy statistics for all monitors, Colorado monitors and the state-held-out test" width="100%">
  <br><em>Figure 6. Accuracy against AQS ground monitors that were held out of training.</em>
</p>

| Test against AQS | R² | Mean absolute error | Bias |
|---|---|---|---|
| Monitors held out, all 59 | 0.71 | 3.40 µg/m³ | −0.78 |
| Monitors held out, Colorado only | 0.74 | 4.06 µg/m³ | −1.81 |
| Whole state held out | 0.52 | 4.48 µg/m³ | +0.11 |

For reference, the mean reading at the monitors is 8.9 µg/m³.

<p align="center">
  <img class="fig" src="./img/standalone/best_model_checks.png" alt="Three panels: hourly predicted against observed NO2, predicted against observed monitor means by state, and the bias at each Colorado monitor" width="100%">
  <br><em>Figure 7. Left: every held-out hour, predicted against observed. Middle: each monitor's mean, predicted against observed. Right: the bias at each Colorado monitor.</em>
</p>

What the checks show:

- **It follows the hours.** At a typical monitor the hour-to-hour correlation with the ground reading is 0.74.
- **It ranks places well.** Monitor means are reproduced with R² 0.75, and 0.84 within Colorado.
- **It tends to underpredict.** When the model predicts about 30 µg/m³, the monitors read about 32 on average. In the highest tenth of observed hours the prediction is 9.5 µg/m³ too low, the same as the ensemble.

<p align="center">
  <img class="fig" src="./img/standalone/predicted_no2_grid_standalone_sqrt_seasons.png" alt="Four small maps of predicted ground NO2 over Colorado for winter, spring, summer and fall" width="100%">
  <br><em>Figure 8. The same map by season. Ground NO2 is highest in the colder months, when the air near the ground mixes less.</em>
</p>

On the map (Figure 1), the cities along the Front Range, Grand Junction and Pueblo stand out, and the interstates show as lines of higher values. Most of the state is predicted between 1.5 and 2.75 µg/m³, and the statewide mean is 2.35 µg/m³, the same as the ensemble's map.

---

## 5. Standalone against the ensemble

Both models were scored on the same rows and the same held-out groups, against the AQS readings.

<p align="center">
  <img class="fig" src="./img/standalone/standalone_vs_ensemble_v8.png" alt="Two bar charts of R squared by state and overall for the standalone and the ensemble, one for monitors held out and one for states held out" width="80%">
  <br><em>Figure 9. R² against AQS for the standalone and the ensemble, by state and overall. Left: monitors held out. Right: each state held out.</em>
</p>

| Model | R², monitors held out | Mean absolute error | R², state held out | Mean absolute error |
|---|---|---|---|---|
| Ensemble v8 (four models) | 0.703 | 3.39 | **0.572** | **4.13** |
| **Standalone (this page)** | **0.711** | 3.40 | 0.520 | 4.48 |
| Standalone, NO2 target | 0.703 | 3.62 | 0.483 | 4.87 |
| Standalone, log target | 0.690 | 3.43 | 0.497 | 4.36 |

- **At monitors it never saw, the standalone equals the ensemble.** The difference of 0.008 is within the noise: resampling the 59 monitors gives a range of −0.013 to +0.026.
- **In a state it never saw, the standalone is clearly weaker.** It is behind by 0.053, with a range of −0.121 to −0.006, and it beat the ensemble in only 1% of resamples.
- **Most of that gap is Utah.** With Utah held out the standalone scores 0.42 against the ensemble's 0.55, and it over-predicts there by 2.3 µg/m³. Colorado held out is the same for both (0.60).
- **Why.** Every tree in the standalone can use the road and night-light inputs. They help at a new monitor inside a region the model knows, but the relation between roads, lights and NO2 learned in three states does not carry cleanly to a fourth. Two of the ensemble's four members have no road inputs, and they hold the ensemble steady in a new state.

**Which to use.** The standalone is the simpler model and is as good where there are monitors in the region. The ensemble remains the better choice for the map, because most of the map is far from any monitor.

---

## 6. Limits

- **Daylight only.** TEMPO measures in sunlight, so there are no night-time values, and the map is a daytime mean.
- **One year, one region.** Trained on 2024 in four states of the interior West.
- **Weaker away from monitors, and more so than the ensemble.** R² falls from 0.71 to 0.52 when a whole state is held out. Wyoming and New Mexico are predicted less well than Colorado and Utah.
- **Peaks are under-predicted.** The near-road monitor in Denver (08-031-0028) is under-predicted by 13 µg/m³.
- **Clean hours are over-predicted** by about 1 µg/m³ in the lowest tenth of observed hours. Hours below 1 µg/m³ were left out of training.
- **Brightness is not emissions.** A dark source, such as an oil and gas field, reads low on the map.
- **No monitors on the eastern plains**, so that part of the map is untested.
- **The map check at monitors is not independent,** because the final model was trained on those monitors. The held-out scores above are the accuracy estimate.
- **The settings were not tuned for a single model.** Depth, tree count and learning rate are the ensemble's; only the target and the share of inputs per tree were varied.

---

## [7. Sources](/bibliography_NO2_model.md)
