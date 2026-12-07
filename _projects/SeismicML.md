---
layout: project
index: 1
title: "SeismicML"
timespan: Oct 2026 - Present
areas:
  - Machine Learning
  - Physics
summary: Distinguishing between Earthquakes and Nuclear Explosions from raw seismogram data using machine learning techniques. An award winning research project at the Anvesha Science Exposition 2026, IISER Trivandrum.
---

![Example Earthquake]({{ '/assets/images/projects/seismicml/example_earthquake.png' | relative_url }}){: style="width: 50%; height: auto;" }

## Abstract

Discrimination between nuclear explosions and natural earthquakes
is an important part of the <b>Comprehensive-Nuclear-Test-Ban-
Treaty</b> (CTBT). The aim of this study is to distinguish between
earthquake and nuclear seismic events purely based on seismogram
analysis from station recordings. The data was sourced from the
IRIS database which includes pre-classified events, divided into
earthquakes and nuclear explosions. Data selection was done to
pick coherent waveforms from multiple stations for the events. Pre-
processing was done to convert instrument data to velocity
amplitudes graphs.

The primary methodology used was frequency and time domain
feature extraction from seismograms using <b>Fast Fourier Transform</b>
(FFT). Two features were used for this analysis, <b>Complexity</b> (C) and
<b>Spectral Ratio</b> (Sr) which are calculated from the initial P-wave
arrival window. The features were split into an 80-20 training and
test sets and trained with logistic regression as a preliminary
demonstration of predictability.

An accuracy of <b>88%</b> was observed.

## Data Collection & Processing

The data was divided into 3 magnitude classes, 4-5, 5-6 and
6-7 for both the nuclear and earthquake events for this
study. 1000+ seismogram recordings were fetched in total,
spanning all classes. Each recording had a duration of 60
minutes, with the window containing the estimated time of
arrival for both P and S waves predicted by the IASP91
velocity earth model.

Out of fetched data, data selection was done visually by
picking coherent waveforms that showed alignment with
theoretical time of arrivals. Multiple recordings for the same
event were picked, from different stations, when appropriate
as they had diverse distance and geographic variables.
A data set of 127 recordings was compiled in total,
comprising of 56 nuclear and 71 earthquakes over all 3
classes. This data set was then frozen.

Data processing included converting raw instrument counts
to velocity amplitude spectrum by removing instrument
response, pre-filtering and detrending to remove instrument
noise and give us consistent waveforms to work with.

![Dataset Worldmap]({{ '/assets/images/projects/seismicml/dataset_map.png' | relative_url }}){: style="width: 50%; height: auto;" }

## Feature Extraction

Two features were identified for the preliminary model, Complexity
($C$) and Spectral Ratio ($S_r$)

<i>(Elkhouly, S.H., Ali, G, 2024)</i>

<b>Complexity</b>

Complexity is the ratio of the
integral of the velocity squared in the
time domain from $t_1$ to $t_2$ divided by the
integral from $t_0$ to $t_1$.

Complexity encodes the energy content in
the waveform over two short windows: $t_0$
to $t_1$ being the short 5 second interval and
$t_1$ to $t_2$ being the longer 30 second
interval. Earthquakes and nuclear
explosions differ in their mechanisms and
so the energy release windows are
observed to be different, thus giving us a
useful feature.

$C = \frac{\displaystyle\int_{t_1}^{t_2} s^2(t)\,dt}{\displaystyle\int_{t_0}^{t_1} s^2(t)\,dt}
\qquad \text{(Ari & Yoshida, 2004)}$

<br>

<b>Spectral Ratio</b>

Spectral Ratio is the ratio of the
integral of the spectral amplitude in the
frequency domain from $h_1$ to $h_2$ divided by
the integral from $l_1$ to $l_2$. Where $h_1$, $h_2$ and
$l_1$, $l_2$ are high and low frequency bands
selected visually by plotting mean
normalized spectral amplitude waveforms
and identifying high and low bands of high
discernibility.

$S_r = \frac{\displaystyle\int_{h_1}^{h_2} a(f)\,df}{\displaystyle\int_{l_1}^{l_2} a(f)\,df}
\qquad \text{(Gitterman & Shapira, 1993)}$

<br>

<div class="report-image-row report-image-row--compact">
  <img src="{{ '/assets/images/projects/seismicml/spectral_ratio_freq.png' | relative_url }}" alt="Spectral Ratio frequency selection">
  <img src="{{ '/assets/images/projects/seismicml/p_wave_window.png' | relative_url }}" alt="P wave window selection">
</div>

<b>Mean normalized spectral amplitude against frequency</b>: 
Spectral amplitude vs Frequency was obtained for a short P wave window
(35 seconds) using Fast Fourier Transform for each waveform.
It was then normalized to $[0, 1]$ relative to maximal amplitude. 
Mean amplitudes were obtained for each category in each magnitude class
and were plotted to show differences in frequency content distribution.

<hr>
<br>

Probability density was plotted
against pre-listed body magnitudes in
the dataset. And Complexity and
Spectral Ratio were individually
plotted against magnitude. Nuclear
data showed strong concentration of
complexity near 0 while larger
variance was observed for
earthquakes. Conversely, for spectral
ratio, strong concentration near 0
was observed for earthquakes while
nuclear data showed higher variance.

<div class="report-image-row report-image-row--compact">
  <img src="{{ '/assets/images/projects/seismicml/complexity.svg' | relative_url }}" alt="Complexity">
  <img src="{{ '/assets/images/projects/seismicml/spectral_ratio.svg' | relative_url }}" alt="Spectral Ratio">
</div>

<div class="report-image-row report-image-row--compact">
<img src="{{ '/assets/images/projects/seismicml/complexity_prob_density.svg' | relative_url }}" alt="Complexity Probability Density">
<img src="{{ '/assets/images/projects/seismicml/spectral_ratio_prob_density.svg' | relative_url }}" alt="Spectral Ratio Probability Density">
</div>

The probability density curves
showed good feature
distinction across all magnitude
classes and were independently
reproduced as in <i>(Elkhouly, S.H.,
Ali, G, 2024)</i>, on the custom
dataset.

<hr>
<br>
## Machine Learning

Feature vectors were created for each data point and
data from each class was mixed with their
corresponding classification. Earthquake was assigned
as the negative class (0) and Nuclear was assigned as
the positive class (1). The features were scaled to $[0,
1]$ and split into a training-test ratio of 80-20.
Currently employing random sampling.
As a preliminary, logistic regression was used as a
linear machine learning model and was trained on the
data.

## Preliminary Results & Ongoing Work

<div class="report-result-row">
  <figure>
    <img src="{{ '/assets/images/projects/seismicml/confusion_matrix.svg' | relative_url }}" alt="Confusion Matrix">
  </figure>
  
  <table class="parameter-table">
    <thead>
      <tr><th scope="col">Parameter</th><th scope="col">Value</th></tr>
    </thead>
    <tbody>
      <tr><th scope="row">Accuracy</th><td>0.88</td></tr>
      <tr><th scope="row">Precision</th><td>0.90</td></tr>
      <tr><th scope="row">Recall</th><td>0.81</td></tr>
      <tr><th scope="row">F1 Score</th><td>0.85</td></tr>
    </tbody>
  </table>
</div>

<div>
    <p>The confusion matrix shows true and false, positive and negative class predictions, where earthquakes are the negative class (0) and nuclear explosions are the positive class (1). The logistic regression model had 14 true negatives and 9 true positives, constituting <strong>23/26 correct predictions</strong>. There was 1 false positive and 2 false negatives, giving an <strong>accuracy of 88%</strong>.</p>
  </div>

#### Current problems and limitations
- Event level splitting is necessary to prevent data leakage
- Geographic concentration in Asia for nuclear data - this could imply the model is learning something along the lines of station to epicenter distances and specific geological traits that can be influencing the features and showing frequency and energy differences
- Nuclear tests are conducted at shallow depths (<2km) so depth is already somewhat of a strong criteria to differentiate between these 2 events, so it would be wiser to account for that by including only earthquake events comparable in depth to nuclear (or the alternative being trying to work on a model that isnt even using parameters like depth or magnitude for a  classification as quick and independent as possible, which was the current goal)
- Dataset is too small, 127 is appropriate for a preliminary test but it should be expanded to have any serious merit
    - Some ways planned to expand dataset: Changing data extraction assumptions and parameters and incorporating more seimometer axes (N-S and E-W)

#### Besides addressing the limitations, there are several areas of ongoing work and inquiry
- Improving data collection methods to increase data quality and quantity.
- Exploring other linear and non-linear models like KNN, Support
Vector Machine, Random Forest.
- Adding additional features, primarily Body Magnitude ($mb$) and
Surface Magnitude ($Ms$).
- Exploring multi-classification for other seismic events (Ex: quarry
blasts)
- Cumulative event classification by using recordings from different
stations as an ensemble to predict classification.

## References

- <i>Elkhouly, S.H., Ali, G. Seismic Discrimination Between Nuclear Explosions and Natural Earthquakes using Multi-Machine Learning Techniques. Pure Appl. Geophys. 182, 4879–4890 (2025). https://doi.org/10.1007/s00024-024-03463-7</i>

- <i>Pignatelli, A., Petrucci, C., Vignoli, V. et al. Deciphering earth's tremors: a machine learning approach to distinguish earthquakes from explosions. J Seismol 29, 525–534 (2025). https://doi.org/10.1007/s10950-025-10284-1</i>

## AI Usage Disclosure

- AI was used for discovering appropriate techniques for time and frequency domain analysis, and for API lookups on the `obspy` library.
- All data extraction, processing, feature extraction and training code was hand authored with AI assistance for CSV boilerplate.

## Source

All source code is available on [Github](https://github.com/astrobits1/seismicml)
