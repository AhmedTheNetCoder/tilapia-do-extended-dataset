# Extended Field Deployment Dataset

**Paper:** "Preliminary Field Evaluation of a Low-Cost IoT Workflow for Dissolved Oxygen Monitoring and Short-Horizon Forecasting in Nile Tilapia Pond Aquaculture"

**Journal:** Sensors (MDPI), 2026, 26, 4242  
**URL:** https://www.mdpi.com/1424-8220/26/13/4242  
**DOI:** 10.3390/s26134242

**Authors:** Ahmed M. Al-Khaldi, Ragavesh Dhandapani, Mohammed A. Al-Badri  
**Affiliation:** National University of Science and Technology, Muscat, Oman

---

## Dataset Overview

| Property | Value |
|----------|-------|
| Deployment Period | 1 May 2026 - 16 June 2026 (47 days) |
| Location | Operational Nile tilapia pond, Oman |
| Sampling Interval | 5 minutes (aggregated from 10-second raw readings) |

This extended dataset was collected during the continued field deployment following the 15-day model-training period (26 March - 10 April 2026) described in the paper.

---

## Files Included

| File | Records | Description |
|------|---------|-------------|
| `raw_readings.csv` | 624,706 rows | Raw 10-second sensor readings |
| `aggregated_data.csv` | 13,537 rows | 5-minute aggregated sensor measurements |
| `event_logs.csv` | 37 events | Operational events: feeding, water changes, maintenance |
| `critical_do_events.csv` | 6 events | Summary of 4 low-DO events and 2 power outages |

**Additional files available on request:**
- `forecast_log.csv` - Real-time forecast predictions
- `validation_log.csv` - Model validation metrics

---

## Data Dictionary: raw_readings.csv

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| timestamp | datetime | ISO8601 | Measurement timestamp (UTC+4) |
| node_id | string | - | Sensor node identifier |
| temp_c | float | Celsius | Temperature reading |
| ph | float | - | pH reading |
| do_mgL | float | mg/L | Dissolved oxygen reading |
| events | string | - | Event flag (if any) |

---

## Data Dictionary: aggregated_data.csv

| Column | Type | Unit/Format | Description |
|--------|------|-------------|-------------|
| timestamp | datetime | ISO8601 | Measurement timestamp (UTC+4) |
| node_id | string | - | Sensor node identifier |
| do_mean | float | mg/L | Mean DO over 5-min window |
| do_min | float | mg/L | Minimum DO in window |
| do_max | float | mg/L | Maximum DO in window |
| do_std | float | mg/L | Standard deviation of DO |
| do_last | float | mg/L | Last DO reading in window |
| do_slope | float | mg/L/min | Rate of change of DO |
| do_delta_prev | float | mg/L | Change from previous window |
| temp_mean | float | Celsius | Mean temperature |
| temp_min | float | Celsius | Minimum temperature |
| temp_max | float | Celsius | Maximum temperature |
| ph_mean | float | - | Mean pH |
| ph_min | float | - | Minimum pH |
| ph_max | float | - | Maximum pH |
| hour | int | 0-23 | Hour of day |
| hour_sin | float | -1 to 1 | Sine encoding of hour |
| hour_cos | float | -1 to 1 | Cosine encoding of hour |
| minute_of_day | int | 0-1439 | Minute of day (0 = midnight) |
| is_daylight | int | 0/1 | Daylight indicator (1 = day) |
| aerator_on | int | 0/1 | Aerator status flag |
| water_change | int | 0/1 | Water change event flag |
| feeding | int | 0/1 | Feeding event flag |
| maintenance | int | 0/1 | Maintenance event flag |
| reading_count | int | - | Valid readings in window |
| valid_window | int | 0/1 | Data quality flag (1 = valid) |

---

## Data Dictionary: event_logs.csv

| Column | Type | Description |
|--------|------|-------------|
| id | int | Event ID |
| timestamp_logged | datetime | When event was logged |
| event | string | Event type (Feeding, Water Change, Critical DO Alert, etc.) |
| note | string | Detailed description |
| operator | string | Person who logged the event |
| start_time | datetime | Event start time |
| end_time | datetime | Event end time |
| reading_id_start | int | First raw reading row index for this event |
| reading_id_end | int | Last raw reading row index for this event |

> **Note:** reading_id values are 0-indexed row numbers in raw_readings.csv (excluding header).  
> To access in pandas: `df.iloc[reading_id_start:reading_id_end+1]`

---

## Data Dictionary: critical_do_events.csv

| Column | Type | Description |
|--------|------|-------------|
| event_number | int | Sequential event number |
| date | date | Date of event (YYYY-MM-DD) |
| start_time | time | Event start time |
| end_time | time | Event end time |
| duration_hours | float | Duration in hours |
| minimum_do_mgL | float | Minimum measured DO (mg/L); `0` is a missing-data placeholder for outage events 2 and 6 |
| min_do_timestamp | datetime | Timestamp of minimum measured DO; not a measurement timestamp for outage events 2 and 6 |
| cause | string | Root cause of the event |
| action_taken | string | Response action |
| recovery_time_min | int | Minutes to recover to 5.0 mg/L (safe level) |
| do_before_event | float | Average DO (mg/L) in 30 min before event |
| reading_id_start | int | First raw reading row index for this event |
| reading_id_end | int | Last raw reading row index for this event |

---

## Critical Events Summary

| Event | Date | Type | Min DO | Duration | Cause |
|-------|------|------|--------|----------|-------|
| 1 | 2026-05-05 | Low-DO Alert | 1.88 mg/L | 2.5 h | Aerator malfunction |
| 2 | 2026-05-12 | Power Outage | N/A (sensor offline) | 3.0 h | Complete system failure |
| 3 | 2026-05-19 | Low-DO Alert | 2.29 mg/L | 2.0 h | Overcrowding stress |
| 4 | 2026-05-27 | Low-DO Alert | 2.66 mg/L | 1.5 h | Aerator pipe disconnected |
| 5 | 2026-06-03 | Low-DO Alert | 1.50 mg/L | 3.5 h | Overfeeding |
| 6 | 2026-06-10 | Power Outage | N/A (sensor offline) | 5.0 h | Extended power failure |

---

## Sensor Specifications

### Dissolved Oxygen Sensor
- **Model:** SEN0237-A (Galvanic DO Probe)
- **Manufacturer:** DFRobot, Shanghai, China
- **Range:** 0-20 mg/L
- **Accuracy:** +/- 0.3 mg/L

### Temperature Sensor
- **Model:** DS18B20 (Waterproof Digital)
- **Manufacturer:** Maxim Integrated, San Jose, CA, USA
- **Range:** -55 to +125 Celsius
- **Accuracy:** +/- 0.5 Celsius

### pH Sensor
- **Model:** Gravity Analog pH Sensor Kit V2
- **Manufacturer:** DFRobot, Shanghai, China
- **Range:** 0-14 pH
- **Accuracy:** +/- 0.1 pH

### Microcontroller
- **Model:** ESP32 DevKit V1
- **Manufacturer:** Espressif Systems, Shanghai, China

---

## Data Quality Notes

### 1. Missing Data
- **Power outages are missing measurements, not low-oxygen events.** No valid dissolved-oxygen readings were collected on 12 May 2026, 04:00–07:00, or 10 June 2026, 04:30–09:30 (Oman time, UTC+4; end times excluded). See [Table 12 in the paper](https://www.mdpi.com/1424-8220/26/13/4242#table_body_display_sensors-26-04242-t012).
- The event CSV stores `0` for the outage minima, and some five-minute rows contain zeros even when `valid_window = 1`. Treat dissolved oxygen as missing during these intervals. Exclude them when scoring low-oxygen alerts, and do not calculate changes across the gaps.
- `valid_window = 0` indicates potentially unreliable readings
- `reading_count < 30` suggests incomplete 5-minute windows

### 2. Calibration
- DO sensor was calibrated at deployment start (May 1, 2026)
- pH sensor was calibrated using standard buffer solutions

### 3. Known Issues
- Brief sensor disconnections may appear as sudden value changes
- Temperature readings may lag during rapid changes

---

## Terms of Use

This dataset is shared to support reproducible research and advance the field of aquaculture monitoring. We kindly ask all users to respect the following terms:

### Citation Requirement

If you use this dataset in your research, you **must** cite the original paper:

> Al-Khaldi, A.M.; Dhandapani, R.; Al-Badri, M.A. Preliminary Field Evaluation of a Low-Cost IoT Workflow for Dissolved Oxygen Monitoring and Short-Horizon Forecasting in Nile Tilapia Pond Aquaculture. *Sensors* **2026**, *26*, 4242. https://doi.org/10.3390/s26134242

**BibTeX:**
```bibtex
@article{alkhaldi2026preliminary,
  title={Preliminary Field Evaluation of a Low-Cost IoT Workflow for Dissolved Oxygen Monitoring and Short-Horizon Forecasting in Nile Tilapia Pond Aquaculture},
  author={Al-Khaldi, Ahmed M. and Dhandapani, Ragavesh and Al-Badri, Mohammed A.},
  journal={Sensors},
  volume={26},
  number={13},
  pages={4242},
  year={2026},
  publisher={MDPI},
  doi={10.3390/s26134242}
}
```

### Usage Guidelines

1. **Academic Use Only** - This dataset is provided for non-commercial academic research purposes.

2. **No Redistribution** - Please do not redistribute this dataset publicly or share access credentials. Interested researchers should request access directly from the authors.

3. **Derivative Works** - If you create derivative datasets or models, please acknowledge the source and link back to the original paper.

4. **Collaboration Welcome** - If your research builds significantly on this data, we welcome the opportunity to collaborate. Feel free to reach out.

### Acknowledgment

We believe in open science and supporting fellow researchers. If you have questions about the data collection methodology, sensor calibration, or need additional context for your analysis, please contact us.

---

## Contact

**Corresponding Author:** Dr. Ragavesh Dhandapani  
**Email:** ragavesh@nu.edu.om

**First Author:** Ahmed M. Al-Khaldi  
**Email:** ahmed200251@nu.edu.om

---

## License

This dataset is shared under academic fair use principles. Commercial use is prohibited without explicit written permission from the authors.
