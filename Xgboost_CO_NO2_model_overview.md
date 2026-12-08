--- 
layout: default
---

# Hourly ground-level NO2 from the TEMPO satellite, XGBoost model trained with 2024 data

 **Hourly nitrogen dioxide (NO2) at ground level** across Colorado from satellite, weather, and geospatial data, with no ground sensor needed at the place being estimated.


<p align="center">
  <img class="fig" src="./img/standalone/predicted_no2_grid_standalone_sqrt.png" alt="Map of predicted mean ground-level NO2 over Colorado on a 0.1 degree grid from the standalone model, with AQS monitor means as circles and a panel of accuracy statistics" width="100%">
  <br><em>Figure 1. Predicted ground-level NO2 over Colorado averaged over 323 days of 2024. Circles are the EPA ground monitors on the same colour scale. The panel on the right lists the accuracy checks against those monitors.</em>
</p>

<div style="overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; margin: 1em 0; color: #222;">
    <tbody>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;"><strong>What it predicts</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">Ground-level NO2 in µg/m³, one value per place and daylight hour</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;"><strong>Inputs</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">TEMPO NO2 column, ERA5 weather, time, roads, night time lights</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;"><strong>Trained and checked against</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">59 EPA AQS ground monitors in Colorado, Utah, New Mexico and Wyoming, 2024</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;"><strong>Accuracy at monitors it never saw</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">R² 0.71, mean absolute error 3.4 µg/m³</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;"><strong>Accuracy in a state it never saw</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">R² 0.52, mean absolute error 4.5 µg/m³</td>
      </tr>
    </tbody>
  </table>
</div>

## Contents

1. [The science question](#1-the-science-question)
2. [The data](#2-the-data)
3. [The model in brief](#3-the-model-in-brief)
4. [How well it works](#4-how-well-it-works)
5. [Limits](#5-limits)
6. [Sources](#6-sources)

---

## 1. The science question

**Can hourly ground-level NO2 be estimated where there is no ground monitor, using a satellite that only sees the whole column of air?**

NO2 is a regulated air pollutant that comes mostly from burning fuel: traffic, power plants, industry, and oil and gas operations. What matters for health is the concentration people breathe at the ground. That is measured by EPA ground monitors, which are sparse and tend to be focused in highly populated areas. Colorado has 18 NO2 monitors in this study, most of them along the Front Range.

<p align="center">
  <img class="fig" src="./img/model_bounding_box.png" alt="Street map showing the bounding box of the study area around Colorado" width="48%">
  <img class="fig" src="./img/aqs_monitors.png" alt="Map of the 59 AQS NO2 monitors in four states, coloured by mean NO2, with the Colorado map area as a dashed box" width="48%">
  <br><em>Figure 2. Left: the area the model is mapped over. Right: the 59 ground monitors used to train and check the model, coloured by their mean NO2. The dashed box is the map area.</em>
</p>

NASA's TEMPO instrument, launched in 2023 in geostationary orbit, scans North America about once an hour in daylight, at a resolution of a few kilometers. But TEMPO measures the **column**: the total NO2 between the ground and the top of the troposphere. The same column can mean very different ground concentrations:

- On a winter morning the air near the ground is trapped in a shallow layer, and the NO2 is concentrated where people breathe.
- On a windy summer day the same amount of NO2 is mixed through a layer one or two kilometers deep, and the ground value is low.

---

## 2. The data

Input data is trained on AQS ground data to create a prediction where ground data is not present. 

<div style="overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; margin: 1em 0; color: #222;">
    <thead>
      <tr>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;">Data</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; color: #fff;">Source</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; color: #fff;">Role</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Hourly ground NO2</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">EPA Air Quality System (AQS) monitors</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">Target and validation</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>NO2 tropospheric column, cloud fraction, uncertainty</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">NASA TEMPO, through EPA's RSIG service</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">How much NO2 is overhead</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Boundary layer height, wind, temperature, humidity, pressure, heat fluxes, cloud, sunlight</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">ERA5 reanalysis (ECMWF)</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">How the column is mixed between the ground and the air above</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Primary and secondary roads</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">US Census TIGER/Line 2024</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">Where traffic borne pollution is happening</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Night time lights</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">NASA Black Marble (VIIRS) 2024 annual composite</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">Where people and activity are</td>
      </tr>
    </tbody>
  </table>
</div>


<div style="overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; margin: 1em 0;">
    <thead>
      <tr>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">Data</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">Source</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">Role</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Hourly ground NO2</td>
        <td style="border: 1px solid #ccc; padding: 8px;">EPA Air Quality System (AQS) monitors</td>
        <td style="border: 1px solid #ccc; padding: 8px;">Target and validation</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">NO2 tropospheric column, cloud fraction, uncertainty</td>
        <td style="border: 1px solid #ccc; padding: 8px;">NASA TEMPO, through EPA's RSIG service</td>
        <td style="border: 1px solid #ccc; padding: 8px;">How much NO2 is overhead</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Boundary layer height, wind, temperature, humidity, pressure, heat fluxes, cloud, sunlight</td>
        <td style="border: 1px solid #ccc; padding: 8px;">ERA5 reanalysis (ECMWF)</td>
        <td style="border: 1px solid #ccc; padding: 8px;">How the column is mixed between the ground and the air above</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Primary and secondary roads</td>
        <td style="border: 1px solid #ccc; padding: 8px;">US Census TIGER/Line 2024</td>
        <td style="border: 1px solid #ccc; padding: 8px;">Where traffic borne pollution is happening</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Night time lights</td>
        <td style="border: 1px solid #ccc; padding: 8px;">NASA Black Marble (VIIRS) 2024 annual composite</td>
        <td style="border: 1px solid #ccc; padding: 8px;">Where people and activity are</td>
      </tr>
    </tbody>
  </table>
</div>


<p align="center">
  <img class="fig" src="./img/tempo_column.png" alt="Map of the mean TEMPO tropospheric NO2 column over Colorado" width="48%">
  <img class="fig" src="./img/era5_example.png" alt="Map of annual mean ERA5 2 meter temperature over Colorado on its 0.25 degree grid" width="48%">
  <br><em>Figure 3. Left: the mean TEMPO NO2 column on the map grid. Right: one ERA5 weather variable (2 m temperature) on its native grid, which is much coarser than the satellite's.</em>
</p>

<p align="center">
  <img class="fig" src="./img/roads.png" alt="Map of interstates and highways in Colorado" width="60%">
  <br><em>Figure 4. Interstates and highways, the source of the model's road inputs.</em>
</p>

A training row is one monitor in one hour: the AQS reading, paired with the nearest TEMPO pixel within 10 km in the same hour, plus the weather, time, road and night-light values for that place. There are 115,660 such rows.

---

## 3. The model in brief

The model is **one XGBoost model that sees every input at once**. XGBoost builds many small decision trees one after another, each one correcting the errors left by the trees before it.

- **Inputs (45):**  the TEMPO column as the nearest pixel, means within 5 and 12 km, earlier hours and the day's mean; its cloud fraction and uncertainty; the ERA5 weather now and over the previous three hours; the hour, month and day of week), plus surface pressure, night lights within 2 and 10 km, and four road inputs (road length within 1 and 5 km, distance to the nearest interstate and to the nearest highway).
- **Square-root target:** the model is trained on the square root of the AQS reading and its output is squared to give µg/m³.
- **Direction rule:** more night light or more road nearby can only raise the prediction, and more distance to a road can only lower it. With only 59 monitors, this stops the trees from using those fixed values as a label for one particular monitor. Essentially limiting the model from "cheating", or memorizing patterns and not the data. 
- **Size:** 1,500 trees, up to 8 questions deep

<p align="center">
  <img class="fig" src="./img/standalone/xgboost_inner_workings_3figs.png" alt="Three panels: the top of the first decision tree, the 15 most used inputs, and leaf sizes by tree number" width="100%">
  <br><em>Figure 5. Inside the model. (a) The first questions of the first tree. (b) The inputs its trees rely on most: road length within 5 km, the TEMPO column, night lights and the boundary layer height. The six fixed site inputs together account for about 30% of the error reduction. (c) Later trees make smaller corrections.</em> 
</p>

**How it is tested.** A model like this can memorize a monitor, so it is never scored on a monitor it trained on. Two tests are used, both against the AQS readings:

- **Monitors held out:** the 59 monitors are split into 10 groups, and each group is predicted by a model trained on the other nine.
- **State held out:** every monitor in one state is removed from training, and that state is then predicted. This is the harder test of whether the model carries to a new region. 

---

## 4. How well it works

<div style="overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; margin: 1em 0; color: #222;">
    <thead>
      <tr>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background-color: #f2f2f2; color: #222;">Test against AQS</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; color: #fff;">R²</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; color: #fff;">Mean absolute error</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; color: #fff;">Bias</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Monitors held out, all 59</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">0.71</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">3.40 µg/m³</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">−0.78</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Monitors held out, Colorado only</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">0.74</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">4.06 µg/m³</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">−1.81</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px; background-color: #f2f2f2; color: #222;"><strong>Whole state held out</strong></td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">0.52</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">4.48 µg/m³</td>
        <td style="border: 1px solid #ccc; padding: 8px; color: #fff;">+0.11</td>
      </tr>
    </tbody>
  </table>
</div>


<p align="center">
  <img class="fig" src="./img/standalone/best_model_overall_stats.png" alt="Table of accuracy statistics for all monitors, Colorado monitors and the state-held-out test" width="100%">
  <br><em>Figure 6. Accuracy against AQS ground monitors that were held out of training.</em>
</p>

<div style="overflow-x: auto;">
  <table style="width: 100%; border-collapse: collapse; margin: 1em 0;">
    <thead>
      <tr>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">Test against AQS</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">R²</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">Mean absolute error</th>
        <th scope="col" style="border: 1px solid #ccc; padding: 8px; text-align: left; background: #f2f2f2;">Bias</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Monitors held out, all 59</td>
        <td style="border: 1px solid #ccc; padding: 8px;">0.71</td>
        <td style="border: 1px solid #ccc; padding: 8px;">3.40 µg/m³</td>
        <td style="border: 1px solid #ccc; padding: 8px;">−0.78</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Monitors held out, Colorado only</td>
        <td style="border: 1px solid #ccc; padding: 8px;">0.74</td>
        <td style="border: 1px solid #ccc; padding: 8px;">4.06 µg/m³</td>
        <td style="border: 1px solid #ccc; padding: 8px;">−1.81</td>
      </tr>
      <tr>
        <td style="border: 1px solid #ccc; padding: 8px;">Whole state held out</td>
        <td style="border: 1px solid #ccc; padding: 8px;">0.52</td>
        <td style="border: 1px solid #ccc; padding: 8px;">4.48 µg/m³</td>
        <td style="border: 1px solid #ccc; padding: 8px;">+0.11</td>
      </tr>
    </tbody>
  </table>
</div>

For reference, the mean reading at the monitors is 8.9 µg/m³.

<p align="center">
  <img class="fig" src="./img/standalone/best_model_checks.png" alt="Three panels: hourly predicted against observed NO2, predicted against observed monitor means by state, and the bias at each Colorado monitor" width="100%">
  <br><em>Figure 7. Left: every held-out hour, predicted against observed. Middle: each monitor's mean, predicted against observed. Right: the bias at each Colorado monitor.</em>
</p>

What the checks show:

- **It follows the hours.** At a typical monitor the hour-to-hour correlation with the ground reading is 0.74.
- **It ranks places well.** Monitor means are reproduced with R² 0.75, and 0.84 within Colorado.
- **It tends to underpredict.** When the model predicts about 30 µg/m³, the monitors read about 32 on average. In the highest tenth of observed hours the prediction is 9.5 µg/m³ too low.

<p align="center">
  <img class="fig" src="./img/standalone/predicted_no2_grid_standalone_sqrt_seasons.png" alt="Four small maps of predicted ground NO2 over Colorado for winter, spring, summer and fall" width="100%">
  <br><em>Figure 8. The same map by season. Ground NO2 is highest in the colder months, when the air near the ground mixes less.</em>
</p>

On the map (Figure 1), the cities along the Front Range, Grand Junction and Pueblo stand out, and the interstates show as lines of higher values. Most of the state is predicted between 1.5 and 2.75 µg/m³, and the statewide mean is 2.35 µg/m³.

---

## 5. Limits

- **Daylight only.** TEMPO measures in sunlight, so there are no night-time values, and the map is a daytime mean.
- **One year, one region.** Trained on 2024 in four states of the interior West.
- **Weaker away from monitors.** R² falls from 0.71 to 0.52 when a whole state is held out. Wyoming and New Mexico are predicted less well than Colorado and Utah.
- **Peaks are under-predicted.** IE: The near-road monitor in Denver (08-031-0028) is under-predicted by 13 µg/m³.
- **Clean hours are over-predicted** by about 1 µg/m³ in the lowest tenth of observed hours. Hours below 1 µg/m³ were left out of training. (I will re-add them a later time, this is an artifact in how I designed the training process from an earlier, less accurate model). 
- **Brightness is not emissions.** A dark source, such as an oil and gas field, reads low on the map.
- **No monitors on the eastern plains**, so that part of the map is untested.
- **The map check at monitors is not independent,** because the final model was trained on those monitors. The held-out scores above are the accuracy estimate.

---

## [6. Sources](/bibliography_NO2_model.md)
