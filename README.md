# Agra AQI Forecasting

Daily AQI and weather data for Agra, 1 Jan 2018 to 15 Dec 2026.

- 01_data_collection_and_cleaning.ipynb: data collection and cleaning
- 02_eda_and_report_outputs.ipynb: analysis and plots
- agra_clean_2018_2026.csv: final cleaned data
- data_dictionary.csv: meaning of each column
- PNG files: EDA plots

Sources: CPCB daily AQI bulletins (2018-2025 via Urbanemissions.info, 2026 from CPCB) and Open-Meteo weather.

Notes: rows with aqi_was_filled = 1 are estimates, so do not score models on them. prominent_pollutant is empty for 2026.
