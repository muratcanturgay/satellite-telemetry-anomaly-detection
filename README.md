# Satellite Telemetry Anomaly Detection

A study of fault detection on **synthetic** satellite telemetry (battery voltage and temperature). We simulate a healthy satellite in low Earth orbit, inject three kinds of faults, and compare how well four families of detectors find them: simple thresholds, Isolation Forest, a physics-informed residual detector, and Isolation Forest with engineered features.

> Turkish version: [`README.tr.md`](README.tr.md)

## Why this project?

Satellites are practically impossible to repair once in orbit, so ground teams watch their telemetry for early signs of trouble. Some faults are easy to see (a value jumps out of range), others are subtle (a slow drift, a sensor that silently freezes). The question here is not "which algorithm is fanciest" but **which kind of information each detector needs to catch each kind of fault**.

## What the notebook does

1. **Simulates healthy telemetry:** 20 orbits of 95 minutes, with a sunlight/shadow cycle. In sunlight the battery charges and the satellite warms up; in shadow the battery discharges and the satellite cools down. Both sensors carry random measurement noise.
2. **Injects three faults** and keeps an answer key that the detectors never see:
   - Temperature spike (20 minutes, +15 °C)
   - Slow battery drift (500 minutes, voltage drifts down by up to 0.3 V)
   - Frozen voltage sensor (100 minutes, stuck at its last value)
3. **Compares detectors.** Everything that learns from data (thresholds, expected profile, Isolation Forest) uses a separate healthy training dataset, the quiet-sensor limit is set by hand, and all methods are scored the same way:
   - **Threshold:** normal range of each sensor plus a safety margin
   - **Quiet sensor:** alarm if the voltage barely varies over 15 minutes
   - **Isolation Forest** on raw values, and with engineered features
   - **Residual detector:** deviation from the *expected healthy profile* at each minute of the orbit

## Results

### Healthy telemetry

![Healthy telemetry](plots/telemetry_healthy.png)

### Telemetry with injected faults

![Telemetry with faults](plots/telemetry_with_faults.png)

### Detector comparison

![Detector comparison](plots/detector_comparison.png)

```
                   Temperature spike  Slow battery drift  Frozen voltage sensor  Overall recall %  False alarms
Method                                                                                                         
Threshold                      100.0                37.4                    0.0              33.4             0
Threshold + quiet              100.0                37.4                   87.0              47.4             0
IF (raw)                       100.0                73.2                   12.0              64.2            18
IF (engineered)                 55.0                79.8                   86.0              80.0            24
Residual + quiet               100.0                88.8                   97.0              90.5             0
```

*IF = Isolation Forest (contamination = 0.01). Percentages are the share of fault minutes detected; false alarms are healthy minutes that were flagged.*

### Key findings

- **No single detector covers every fault.** Thresholds catch the value-based fault (spike), the quiet-sensor check catches the frozen sensor, and the residual detector catches the slow drift.
- **The right information beat the more complex model.** The residual + quiet combination detected 90.5% of fault minutes with 0 false alarms, while Isolation Forest with engineered features detected 80.0% with 24 false alarms. Isolation Forest makes its random cuts only within the range seen in training, so it cannot rate a value far beyond that range as "more anomalous", and the strong deviation signal gets diluted among the other features.
- **Sensitivity and false alarms trade off.** A more sensitive Isolation Forest (higher `contamination`) catches more faults but raises more false alarms.

## Limitations

- **Synthetic data:** every orbit is identical, so the expected profile fits perfectly. Real telemetry is messier (changing loads, seasons), which would make the residual approach harder and could favor learning-based methods.
- One example of each fault; results are counted **per minute**, not per fault event, and detection delay is not analysed.
- **No hyperparameter tuning and no separate validation set.** `K = 4`, the 15-minute window and the 0.002 V quiet threshold were chosen by convention, but a few K values and feature sets were also looked at on the test data during development, so the numbers are not the results of a perfectly untouched exam.
- The first orbit is treated as a warm-up and ignored in training and evaluation.

## Running it

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook satellite_anomaly_detection_en.ipynb
```

Or upload the notebook to Google Colab and use *Run all*. All outputs are reproducible: the random generators use fixed seeds.

## Author

Muratcan Turğay — Electrical and Electronics Engineering student,
Van Yüzüncü Yıl University. [GitHub](https://github.com/muratcanturgay)
