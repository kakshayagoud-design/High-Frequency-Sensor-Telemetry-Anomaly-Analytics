# High-Frequency-Sensor-Telemetry-Anomaly-Analytics
Analysis of industrial sensor telemetry data to detect anomalies and predict equipment failures using Python.
# High-Frequency Sensor Telemetry & Anomaly Waveform Analytics

## Project Overview
This project analyzes simulated industrial sensor telemetry data to identify abnormal machine behavior and explore predictive maintenance techniques.

## Objectives
- Generate industrial sensor telemetry data.
- Clean and preprocess sensor readings.
- Analyze machine vibration, temperature and sound levels.
- Identify unusual sensor patterns.
- Explore machine anomaly detection.

## Dataset Details
- Total Records: 2,000
- Total Columns: 6
- Machines: Machine A, Machine B and Machine C
- Data Type: Simulated sensor telemetry data

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Visualizations
1. Machine Vibration Over Time
2. Machine Temperature Over Time
3. Machine Sound Level Over Time

## Project Files
- `sensor_telemetry_data.csv` – Sensor dataset.
- `Sensor_Telemetry_Anomaly_Analysis.ipynb` – Python analysis notebook (to be uploaded).

## Current Progress
- GitHub repository created.
- Simulated sensor dataset generated.
- Dataset uploaded to GitHub.
- Initial data inspection completed.
- Vibration and temperature graphs generated.

## Note
This project uses simulated sensor readings for educational and analytical purposes. It does not use live industrial machine data.
### Vibration Anomaly Analysis
- Applied statistical anomaly detection using the 3-standard-deviation rule.
- Calculated rolling RMS to measure vibration energy.
- Identified high-energy vibration periods.
- Visualized possible anomalies and vibration energy patterns.
- Exported the final analyzed dataset as `final_sensor_analysis.csv`.

- ### Wavelet Transform & Matrix Profile Analysis
- Applied Discrete Wavelet Transform using PyWavelets.
- Reconstructed the vibration signal.
- Calculated Matrix Profile using STUMPY.
- Identified possible unusual vibration patterns (discords).
- Compared repeated vibration patterns (motifs).
- Exported Matrix Profile results to CSV.

- ### Machine Learning & RUL Analysis
- Extracted statistical features from vibration signals.
- Applied Isolation Forest for anomaly detection.
- Visualized normal and abnormal vibration patterns.
- Created a simulated Remaining Useful Life (RUL) dataset.
- Trained a Random Forest Regression model.
- Evaluated predictions using MAE and R² score.
- Saved RUL prediction results as a CSV file.

**Note:** RUL values are simulated for demonstration and do not represent actual equipment failure predictions.

### Automated Maintenance Alert System
- Calculated vibration RMS thresholds.
- Generated automated maintenance warnings.
- Identified high-energy vibration periods.
- Visualized normal and warning conditions.
- Exported maintenance alert results to CSV.

**Note:** Alerts are generated using simulated sensor data and statistical thresholds.

### Sensor Spike Detection and Load Testing

- Simulated abnormal vibration spikes in sensor telemetry data.
- Extracted statistical features from the simulated spike data.
- Applied the trained Isolation Forest model to identify potential anomalies.
- Visualized normal and anomalous sensor windows.
- Saved the results in `sensor_spike_detection_results.csv`.

**Note:** This is an offline simulation using synthetic sensor data, not a live industrial load test.

## Project Conclusion

This project demonstrates sensor telemetry analysis and predictive maintenance using simulated industrial vibration data.

### Key Outcomes
- Generated and analyzed high-frequency sensor signals.
- Applied FFT and Wavelet transforms for signal analysis.
- Used Matrix Profile to identify waveform patterns and unusual segments.
- Applied Isolation Forest for anomaly detection.
- Built a simulated Remaining Useful Life (RUL) model.
- Created threshold-based maintenance alerts.
- Developed a Power BI predictive maintenance dashboard.
- Generated automated maintenance reports.
- Tested anomaly detection using simulated sensor spikes.

### Tools and Technologies
Python, Google Colab, Pandas, NumPy, Matplotlib, Scikit-learn, PyWavelets, STUMPY, and Power BI.

### Project Limitations
The dataset is simulated. RUL values are artificial demonstration targets. The dashboard uses Power BI rather than Grafana, and Kafka streaming was not implemented in this prototype.

### Future Improvements
Integrate real sensor data, Kafka-based streaming, Grafana monitoring, and validated RUL models.
