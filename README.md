# Tesla Stock Financial Analysis

A small Streamlit dashboard for exploring Tesla (TSLA) historical prices and basic risk metrics. It reads the provided training/testing CSV files, builds a time-indexed DataFrame, and shows price trends, moving averages, volume, daily returns, and short-window volatility.

## Features
- Interactive Streamlit dashboard
- Price trend visualization with optional 20-day moving average
- Trading volume bar chart
- Daily returns and 20-day rolling volatility (risk analysis)
- Simple sidebar filters for date range and toggling analyses

## Stack
- Language: Python 3.8+
- Framework/runtime: Streamlit
- Notable libraries: pandas, matplotlib, seaborn (visual styling)

## Files
- `finance.py` — main Streamlit app (entrypoint)
- `requirements.txt` — Python dependencies
- `TSLA training.csv`, `TSLA Testing.csv` — sample datasets used by the app

## Expected data schema
The app expects the CSV files to contain standard OHLCV columns. At minimum the following column names are used:
- `Date` — date string parseable by pandas (e.g. `YYYY-MM-DD`)
- `Open` — opening price
- `High` — high price
- `Low` — low price
- `Close` — closing price (used for trend, metrics, returns)
- `Volume` — trading volume

If your CSVs use different column names, rename them or adjust `finance.py` accordingly.

## Quick start — run locally
1. Create and activate a virtual environment (optional, recommended)
   - macOS / Linux:
     ```
     python3 -m venv venv
     source venv/bin/activate
     ```
   - Windows (PowerShell):
     ```
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Start the Streamlit app:
   ```
   streamlit run finance.py
   ```

4. In the app sidebar choose the start/end dates and toggle "Show Moving Average" or "Show Risk Analysis".

Notes:
- The CSV files included in the repo have spaces in their names (`TSLA training.csv`, `TSLA Testing.csv`). Keep them in the same directory as `finance.py` or update the paths in `finance.py`.
- The app currently computes a 20-day moving average and a 20-day rolling volatility inside the script. Modify the rolling window in `finance.py` if you need a different period.

## How it works (brief)
- `finance.py` loads the two CSVs, concatenates them, parses `Date` into a datetime index and sorts.
- The dashboard presents:
  - Latest / highest / lowest price metrics from the filtered date range
  - Price trend line (with optional 20-day MA)
  - Volume bar chart
  - Daily returns (%) and rolling volatility (20-day standard deviation)
- Visuals are created with Matplotlib and displayed in Streamlit.

## Development notes / suggestions
- Add argument parsing or a config file to point to different datasets for reusability.
- Persist the moving-average window and volatility window as sidebar sliders (improve UX).
- Add data validation and clearer error messages when required columns are missing.
- Consider packaging this as a small app with Docker for consistent deployment.

## Troubleshooting
- If Streamlit fails to start, ensure your Python version is >= 3.8 and dependencies installed.
- If plots are empty, verify the `Date` column was parsed correctly and the selected date range contains rows.

## Contributing
PRs and improvements welcome — add new features (e.g., technical indicators), refactor plotting into functions, or add tests.

## License
Add a LICENSE file if you want to make the project open source (MIT recommended for small projects).

## Contact
For questions about this repo, open an issue or contact the repo owner.
