# Agra AQI Forecasting

Daily AQI and weather data for Agra, 1 Jan 2018 to 15 Dec 2026.

- 01_data_collection_and_cleaning.ipynb: data collection and cleaning
- 02_eda_and_report_outputs.ipynb: analysis and plots
- 03_fill_pollutant.ipynb: adds 2026 main pollutant
- 04_live_data.ipynb: fetches recent AQI and weather for live prediction
- agra_clean_2018_2026.csv: final data
- data_dictionary.csv: column meanings
- PNG files: EDA plots

Sources: CPCB daily AQI bulletins (2018-2025 via Urbanemissions.info, 2026 from CPCB) and Open-Meteo.

Note: rows with aqi_was_filled = 1 are estimates. Do not score models on them.
