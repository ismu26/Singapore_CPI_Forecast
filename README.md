# Singapore_CPI_Forecast
Shiny app for forecasting Singapore CPI YoY using ARIMA/ARIMAX models. Includes shock simulations for oil and Stage2 variables, dynamic backtesting, confidence intervals, and data export. Designed for scenario analysis and interactive macroeconomic forecasting.

**Features**
CPI YoY forecasts using ARIMA/ARIMAX
Rolling backtest with naïve RMSE comparison
Custom oil and Stage2 YoY shock inputs
Flexible date range selection
Export forecasts as CSV
Interactive UI with historical vs forecast comparison

**Data Requirements**
The app expects a locally sourced dataset containing:
Monthly CPI index
Oil price (e.g. WTI average)
Stage2 or comparable macro variable
Replace the placeholder file path in the code with your own data source
