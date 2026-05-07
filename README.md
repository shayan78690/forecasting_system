# Sales Forecasting System

This project forecasts the next 8 weeks of beverage sales for 43 US states. It trains 4 different models, picks the best one for each state, and lets you access the forecasts through a simple API.

---

## What's in this folder

```
project/
│
├── Forecasting_Case-_Study.xlsx      <- the dataset, keep it here
├── Sales_Forecasting_System.ipynb   <- run this first
├── api.py                            <- run this after the notebook
│
├── forecasts_8weeks.csv             <- gets created after running notebook
├── forecasts_8weeks.json            <- gets created after running notebook
├── model_comparison_summary.csv     <- gets created after running notebook
├── forecast_plot.png                <- gets created after running notebook
└── best_model_distribution.png      <- gets created after running notebook
```

---

## How to run

### 1. Install the libraries

Run this in your terminal once:

```bash
pip install prophet xgboost tensorflow statsmodels flask scikit-learn pandas numpy matplotlib openpyxl holidays
```

Or just run Cell 1 in the notebook, it does this for you. After that restart the kernel.

### 2. Run the notebook

Open `Sales_Forecasting_System.ipynb` in Jupyter and run all cells from top to bottom.

It will load the data, train all 4 models for each state, pick the best one, and save the forecasts. This takes around 30-60 minutes depending on your machine so just let it run.

Once it's done you'll see the output files (csv, json, png) appear in your folder.

### 3. Start the API

Open a new terminal in the same folder and run:

```bash
python api.py
```

You should see something like:
```
Starting Forecasting API on http://127.0.0.1:5000
```

Keep this terminal open. The API is now running.

### 4. Test it in your browser

Open your browser and try these URLs:

```
http://127.0.0.1:5000/health
http://127.0.0.1:5000/states
http://127.0.0.1:5000/forecast/California
http://127.0.0.1:5000/forecast/Texas?weeks=4
http://127.0.0.1:5000/best-models
```

To stop the API press `Ctrl + C` in the terminal.

---

## API endpoints

| URL | What it does |
|-----|-------------|
| `/health` | check if the API is running |
| `/states` | list all 43 states |
| `/forecast/<state>` | get 8 week forecast for a state |
| `/forecast/<state>?weeks=4` | get forecast for fewer weeks (1 to 8) |
| `/best-models` | see which model was selected for each state |

---

## Models used

- **SARIMA** — classic statistical model, good at picking up seasonal patterns
- **Prophet** — Facebook's forecasting library, works well with business sales data
- **XGBoost** — uses lag and calendar features, very fast to train
- **LSTM** — deep learning model, learns patterns from sequences of past sales

All 4 models are trained and then compared on the last 8 weeks of actual data. Whichever has the lowest error (MAPE) gets used for that state's forecast.

---

## Features used for training

The model uses these inputs to make predictions:

- sales from 1 week ago, 4 weeks ago, and 7 weeks ago
- rolling average and standard deviation over 4 weeks and 12 weeks
- month, week of year, day of week, quarter
- whether there's a US public holiday in that week

---

## Common issues

**API says forecasts_8weeks.json not found** — the notebook hasn't finished running yet. Wait for it to complete fully.

**Port already in use** — change the port in api.py from 5000 to 5001 and try again.

**SARIMA failed for some states** — this is expected for a few states due to memory limits. The other 3 models still run fine and the best one gets picked from those.