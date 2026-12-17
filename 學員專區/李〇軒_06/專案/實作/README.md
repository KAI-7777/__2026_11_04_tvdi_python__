# Public Dashboard Demo

This folder is the only project content intended for the public GitHub repository.
It contains a Streamlit dashboard and a ZIP archive of synthetic sample data,
including 30 synthetic color codes for the top-20 color ranking chart.
The archive does not contain the original customer or transaction records.

## Run locally

On Windows, double-click `start.bat`.

To run manually:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

## Deploy

Create a GitHub repository from this folder, then deploy `app.py` with Streamlit
Community Cloud. Keep `sample_data.zip` beside `app.py`.

All sample rows, customer codes, product names, and benchmark figures in this
demo are illustrative only; they are not actual business records or results.
