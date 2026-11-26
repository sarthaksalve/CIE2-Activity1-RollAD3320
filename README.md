IAM Failed Login Forecasting & Anomaly Detection (Activity 1)


Activity Description

This project covers Activity 1, focused on analyzing Identity and Access Management (IAM) authentication logs and building a time-series regression baseline to forecast failed login attempts across 5-minute intervals and detect anomalous login spikes.

Dataset & Source

Source File: iam_anomaly_2026.jsonl (10,378 authentication log records across 21 fields, including timestamp, event_type, category, client_ip, http_status, duration_ms, and label).

Filtered Subset: Extracted 1,265 failed login records corresponding to auth_access_log_failed (1,106) and auth_login_failed_rejected (159).

Time-Series Dataset: Resampled failed login events into 2,183 five-minute intervals, yielding 2,180 complete modeling rows after removing initial lag NaN values.

Work Completed

Exploratory Data Analysis & Cleaning: Loaded JSONL logs, inspected schema/null values, verified zero duplicate rows, and analyzed event_type and category distributions.

Time-Series Aggregation & Visualization: Filtered failed authentication events, resampled them into 5-minute buckets, and visualized login attempt spikes over time (peaking at 24 failed attempts in a single 5-minute window).

Feature Engineering: Created temporal and lag-based features from timestamps and historical counts: hour, day (day of week), previous_login_count (shift(1)), and a 3-interval rolling_avg (shift(1).rolling(3).mean()).

Chronological Train-Test Split & Modeling: Performed a time-ordered 80/20 split (1,744 training intervals / 436 testing intervals), trained a LinearRegression model, evaluated residuals, and plotted actual vs. predicted failed login counts.

Key Results

Evaluated on the 436 five-minute test intervals:

Mean Absolute Error (MAE): 0.87 failed login attempts per 5-minute interval.

Root Mean Squared Error (RMSE): 1.71 failed login attempts per 5-minute interval.

Key Takeaway: The linear regression baseline tracks low-activity baseline periods well, while sudden attack bursts (such as brute-force or protocol abuse spikes) produce larger residuals—making residual thresholding or non-linear/tree-based models effective next steps for alerting on anomalous login spikes.

https://github.com/complexiota.
