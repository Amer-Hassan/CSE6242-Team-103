# NFL 4th Down Decision Tool — Team 103 (CSE 6242)

Robert Borik, Amer Hassan, Emil Mihaylov, Siddhi Shah, Sadaf Shehzad, Caleb Yoon

Should an NFL team go for it, kick a field goal, or punt on fourth down? This project answers that with win probability (WP) and expected points (EP) models built on [nflverse](https://github.com/nflverse) play-by-play data, measures how certain each recommendation is, models why coaches are more conservative than the models suggest, and presents it all in an interactive Flask + D3.js tool.

## Repository layout

```
Final Submission/        Everything needed to reproduce the final report
├── README.txt           Description, installation and execution instructions
└── CODE/
    ├── requirements.txt Python packages for all of CODE
    ├── decision_tool/   Flask + D3 web tool, WP decision engine, nfl4th benchmark, user study
    ├── ep_model/        Empirical expected points model and game-level bootstrap
    └── disappointment/  Disappointment-adjusted EP model and calibration of d
Extra Analysis/          Exploratory work and earlier versions not used in the final report
```

## Where each result in the report comes from

| Report section | Code |
|---|---|
| WP decision engine, Equations (1)–(3), interface views | `CODE/decision_tool/decision_engine.py`, `app.py`, `static/`, `templates/` |
| Outcome-resampling uncertainty (400 resamples) | `CODE/decision_tool/decision_engine.py` (Analyze uncertainty view) |
| Empirical EP model, Equation (4), late-game rules | `CODE/ep_model/s0.epa_calc.ipynb`, `evaluate_frame.py` |
| Game-level bootstrap (1,000 resamples) | `CODE/ep_model/s1.epa_bootstrap.ipynb`, `s2.epa_evaluate_situation.ipynb` |
| Disappointment adjustment, Equation (5) | `CODE/disappointment/Disappointment.ipynb` |
| Experiment 1: nfl4th comparison | `CODE/decision_tool/benchmark/` |
| Experiment 2: recommendation certainty | `CODE/decision_tool/decision_engine.py` |
| Experiment 3: EP model vs. coaches | `CODE/ep_model/s0.epa_calc.ipynb`, `CODE/disappointment/Disappointment.ipynb` (d = 0) |
| Experiment 4: disappointment sensitivity | `CODE/disappointment/Disappointment.ipynb` |
| Experiment 5: user study | `CODE/decision_tool/study/`, `/study` page of the tool |

## Quick start

Requires Python 3.10–3.13 (scikit-learn 1.6.1, which the saved models need, has no build for newer versions).

```bash
cd "Final Submission/CODE"
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

cd decision_tool
python app.py                     # then open http://127.0.0.1:5001
```

Full instructions for every component are in [`Final Submission/README.txt`](Final%20Submission/README.txt).

## Data

All data comes from nflverse play-by-play (2021–25 seasons). The notebooks download it automatically with `nflreadpy`. The decision tool ships with the small derived outcome tables it needs in `decision_tool/data/`, so it runs offline apart from loading D3.js.
