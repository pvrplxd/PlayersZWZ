# PlayersZWZ models: evaluation report

Generated 2026-12-02 15:10 UTC.

> **Data is simulated.** Everything below is trained and tested on a simulated Lahore (no real people), built to match how pickup sport works there. Real interaction data is logged in the app (`interaction_events`) and the same pipeline retrains on it as it grows.

## Dataset

| Item | Count |
|---|---:|
| Players | 6,000 |
| Venues | 342 |
| Games | 40,000 |
| Times a player saw a game | 1,039,430 |
| Join requests among those | 10.5% |
| Chat messages | 40,000 (5.4% abusive) |
| Accounts with misuse behaviour | 227 |
| Period | 2026-06-01 to 2026-11-28 |

## A2: who will join a game

Trained on all but the last 30 days, tested on the last 30 days (1,039,430 rows in all). Precision@5 / recall@5: for each game, alert the 5 players the model ranks highest; how many of them asked to join, and what share of all joiners they were.

| Model | ROC-AUC | PR-AUC | Precision@5 | Recall@5 |
|---|---:|---:|---:|---:|
| rules (A1) | 0.694 | 0.206 | 19.6% | 36.3% |
| logistic regression | 0.770 | 0.290 | 23.6% | 43.6% |
| gradient boosting (used) | 0.790 | 0.311 | 25.2% | 46.7% |

Alerts picked by the gradient boosting model reach 1.3× as many interested players as the rules alone.

What matters most (gradient boosting importance):

| Signal | Importance |
|---|---:|
| join_habit | 0.323 |
| sport | 0.139 |
| distance_vs_usual | 0.105 |
| level | 0.079 |
| available | 0.077 |
| usual_time | 0.049 |
| fee | 0.041 |
| kind_players | 0.037 |
| proximity | 0.032 |
| played_with_host | 0.022 |
| late_vs_usual | 0.022 |
| soon | 0.017 |
| reliable | 0.015 |
| court_not_booked | 0.013 |
| court_booked | 0.011 |
| fee_vs_usual | 0.010 |
| filling | 0.007 |
| kind_opponent | 0.001 |
| late | 0.000 |

## A5: abusive chat messages (English and Roman Urdu)

Tested on 8,000 held-out messages, including disguised spellings and rough-but-fine phrases ("that shot was sick", "ganda pitch hai").

| Precision | Recall | F1 | ROC-AUC |
|---:|---:|---:|---:|
| 0.993 | 0.923 | 0.957 | 0.958 |

Flags go to the admin queue; nothing is removed automatically.

## A4: unusual accounts

Isolation forest on per-account behaviour (no labels used in training). Of the 227 accounts it ranks most unusual, 74% are among the simulated spammers, no-show offenders and scammers. ROC-AUC 0.973.

Flags go to the admin queue; accounts are never suspended automatically.

## Limits

- Simulated data reflects our assumptions about players; real behaviour will differ. The rules (A1) stay as the fallback, and every model reports its version.
- Nobody can predict everyone: even the simulation's hidden "true" join probabilities only reach ROC-AUC 0.824, because people are unpredictable. The chosen model reaches 0.790.
- Exported JSON models score like scikit-learn: largest differences 1.9e-07 (A2), 2.4e-07 (A5), 6.7e-14 (A4).
