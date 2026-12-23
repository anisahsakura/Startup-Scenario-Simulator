# Startup Scenario Simulator

A starter project for exploring startup scenarios using city and foreign-exchange
data. The project is organized to keep original downloads separate from cleaned
data and to record sources, data quality, decisions, and experiments.

## Set up

Python 3.11 or newer is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Run

Start Jupyter to explore the notebooks:

```bash
jupyter notebook
```

The notebooks in `notebooks/` are starter files. The Streamlit app and simulation
are placeholders for later development; run the app with
`streamlit run app/streamlit_app.py` once it is implemented.

## Project layout

- `data/raw/` holds original downloads and is excluded from version control.
- `data/clean/` holds prepared datasets used by analysis.
- `docs/` holds source, data-quality, decision, experiment, and AI cofounder logs.
- `src/` holds reusable project code.
- `notebooks/` holds exploratory analysis and baseline-model work.
- `app/`, `excel/`, and `report/` hold the app, baseline check, and report draft.

Do not edit source downloads in `data/raw/`; write cleaned or derived data to
`data/clean/`.
