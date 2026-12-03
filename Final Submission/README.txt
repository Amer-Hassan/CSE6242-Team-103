NFL 4th Down Decision Tool - Team 103 (CSE 6242)
Robert Borik, Amer Hassan, Emil Mihaylov, Siddhi Shah, Sadaf Shehzad, Caleb Yoon

DESCRIPTION
-----------
This package recommends whether an NFL team should go for it, kick a field goal,
or punt on fourth down, and shows how close the alternatives are. It contains
three components, all built on nflverse play-by-play data:

1. CODE/decision_tool - Interactive Flask + D3.js web tool. A win probability (WP)
   engine combines four pre-trained scikit-learn models (conversion, field goal,
   punt, win probability; fitted on 2022-24) with observed post-play outcomes to
   estimate the WP of each option. The interface has six views: scenario builder,
   decision analysis, yards-to-go sensitivity, decision map, outcome-resampling
   uncertainty (400 resamples), and a comparison with nfl4th on held-out 2025
   plays. A separate /study page runs the 12-scenario user study (static table vs.
   interactive charts). Subfolders benchmark/ and study/ reproduce the nfl4th
   comparison and the user-study analysis.

2. CODE/ep_model - Fully empirical expected points (EP) model with late-game rules,
   plus a game-level bootstrap (1,000 resamples) that gives intervals for each
   option's EP, its margin over the runner-up, and how often it ranks first.

3. CODE/disappointment - EP model with a disappointment penalty based on Bell (1985).
   Calibrates the sensitivity coefficient d on 2024 coaching decisions and compares
   agreement with coaches on 2025 decisions.

INSTALLATION
------------
Requires Python 3.10-3.13 (and R only to re-run the optional nfl4th benchmark).

  cd CODE
  python -m venv .venv
  .venv\Scripts\activate          (macOS/Linux: source .venv/bin/activate)
  pip install -r requirements.txt

scikit-learn must stay at 1.6.1 so the saved models in decision_tool/models load.
The notebooks download nflverse data on first run, so an internet connection is
needed. The web tool loads D3.js from a CDN, so it also needs internet access.

Optional nfl4th benchmark: install R, then run
  Rscript -e "install.packages('nfl4th', repos='https://cloud.r-project.org')"

EXECUTION
---------
Decision tool (main demo):
  cd CODE/decision_tool
  python app.py
  Open http://127.0.0.1:5001 for the tool, or http://127.0.0.1:5001/study for the
  user study. The default scenario (4th & 3 at the opponent's 40, trailing by 4,
  Q4 5:00) shows the go / field goal / punt WP estimates reported in the paper.

Expected points model and bootstrap (run in CODE/ep_model, in order):
  s0.epa_calc.ipynb              builds the EP tables and grades 2025 decisions
  s1.epa_bootstrap.ipynb         1,000 game resamples (saved results are included
                                 in epa_bootstrap_tables.npz, so this can be skipped)
  s2.epa_evaluate_situation.ipynb  EP with intervals for any situation

Disappointment model:
  Open CODE/disappointment/Disappointment.ipynb and run all cells.

nfl4th benchmark and user-study analysis: see
  CODE/decision_tool/benchmark/README_BENCHMARK.md and
  CODE/decision_tool/study/README_STUDY.md
