# Medical Data Visualizer

Visualize and analyze a medical examination dataset using Pandas, Seaborn and Matplotlib.

## Setup
1. Create virtualenv and activate it:
   - `python -m venv venv`
   - Windows: `.\venv\Scripts\Activate.ps1`
   - macOS/Linux: `source venv/bin/activate`

2. Install dependencies:
   `pip install -r requirements.txt`

3. Make sure `medical_examination.csv` is in project root.

## Run
`python main.py`  # saves catplot.png and heatmap.png

## Tests
`pytest -q`
