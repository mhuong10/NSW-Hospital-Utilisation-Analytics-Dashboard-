# NSW Hospital Utilisation Analytics Dashboard

Interactive Dash/Plotly dashboard for monitoring statewide hospital utilisation across NSW Local Health Districts (LHDs). Built for QBUS5010 (Group 105).

> All data is **synthetic mock-up data** generated for the assignment. It does not represent real patients or real hospital performance.

## Dashboard elements

| Element | Description |
|---|---|
| A | Global filter panel: date range, LHD, hospital tier, admission type (IPD/OPD), ICD-10 code |
| B | KPI cards: bed occupancy rate (BOR) vs 85% benchmark, patient encounters, IPD average length of stay |
| C | Bed occupancy rate by LHD, with districts above the 85% benchmark highlighted |
| D | Hospital activity trend (IPD vs OPD), quarterly or monthly |
| E | Map of NSW LHDs sized by encounters, with alert rings for benchmark breaches |
| F | IPD average length of stay by quarter |
| G | Patient age cohort split, IPD vs OPD |

## Repository contents

| File | Purpose |
|---|---|
| `dashboard.ipynb` | Main dashboard code (Dash app) |
| `data_generation.ipynb` | Script that generates the synthetic dataset |
| `hospital_mockup_data.csv` | Synthetic dataset: 30,000 patient encounters, Jan 2023 – Aug 2026, 9 LHDs |
| `requirements.txt` | Python dependencies |

## How to run

### Google Colab (as originally built)
1. Open `dashboard.ipynb` in Colab.
2. Upload `hospital_mockup_data.csv` to `MyDrive/` or to the Colab working directory.
3. Run all cells. The second cell prints an IP address, which is the localtunnel password.
4. Open the `loca.lt` link from the last cell and paste the IP when prompted.

Optional: add a `MAPBOX_TOKEN` in Colab Secrets to get the dark map style. Without it, the map falls back to OpenStreetMap.

### Locally
```bash
pip install -r requirements.txt
```
Then run the dashboard code from `dashboard.ipynb` (skip the Colab-only `drive.mount` / `userdata` / localtunnel parts). The app serves at `http://127.0.0.1:8050`.

## Dataset fields

`Patient_ID, Hospital_ID, Local_Health_District, Hospital_Tier, Baseline_Bed_Count, Admission_Type, Triage_Date_Time, Admission_Date_Time, Discharge_Date_Time, Length_of_Stay_Days, ICD-10_Code, Age, Age_Cohort, Residential_Postcode`

## Tech stack
Python · pandas · NumPy · Plotly · Dash
