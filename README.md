# WiDS-Global-Datathon-2026
Predicting Time-to-Threat for Evacuation Zones Using Survival Analysis

The WiDS Global Datathon  is part of a nearly decade-long, women-led global initiative to create meaningful entry points into applied data science and AI for women and underrepresented communities. What began in 2018 at Stanford as a small learning-focused competition has grown into the world’s largest women-centered gateway into data and AI careers—supported by a community that values learning, collaboration, and real-world impact over leaderboard optimization alone.

The 2026 Datathon builds on this legacy by focusing on wildfire risk and evacuation planning, asking participants to predict time-to-threat for evacuation zones under realistic emergency-response constraints. The challenge emphasizes learning by doing: working with sparse data, uncertainty, censoring, and imperfect signals—conditions that reflect how public-sector and disaster-response decisions are actually made.

# Official Kaggle Competition

WiDS Global Datathon 2026 (Kaggle):
👉 https://www.kaggle.com/competitions/WiDSWorldWide_GlobalDathon26

# My Role & Technical Contributions

I served as a Datathon developer for the WiDS Global Datathon 2026, contributing to the design and implementation of the challenge infrastructure. My work focused on ensuring that the competition reflected real emergency-response decision-making rather than artificial optimization.

# Key contributions included:

Designing the survival-analysis framing to model time-to-threat instead of binary outcomes

Defining censoring semantics and horizon-based targets aligned with real wildfire observation windows

Contributing to evaluation logic and metric validation, including safeguards against metric gaming

Supporting participant education and workshops, emphasizing interpretability and modeling choices rather than a single “correct” solution

Due to competition integrity requirements, datasets, labels, and evaluation code are not included in this repository.

# About the Challenge

Participants are given early-stage wildfire observations and asked to estimate when (or whether) a fire may reach evacuation zones within multiple time horizons. The problem is intentionally constrained to reflect real-world conditions:

Limited effective sample sizes

Right-censored outcomes

Uncertainty in late-stage fire behavior

Tradeoffs between calibration, ranking, and operational usefulness

The Datathon prioritizes robust, interpretable, and well-reasoned models, encouraging participants—many of whom are first-time competitors—to learn survival analysis, probabilistic reasoning, and responsible model evaluation.

# Citation

Bryan Muñoz, María Cruz, *Valentina Torres da Silva*, Yao Yan, Gabe Schine, WiDS Worldwide, and WatchDuty. WiDS Global Datathon 2026.
https://kaggle.com/competitions/WiDSWorldWide_GlobalDathon26
, 2026. Kaggle.
