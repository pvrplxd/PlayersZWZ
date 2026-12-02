# AI engine

[← Back to README](../README.md) · [Model report](reports/model-report.md)

PlayersZWZ's AI is a set of small machine-learning models, each answering one narrow question. They do not chat or reason; they turn facts into a score. They are our own: trained with scikit-learn, with no external AI services.

## The models

**Join prediction.** For a player and a game it estimates how likely the player is to ask to join. Signals: sport, distance relative to their usual range, free days, usual playing time, level match, host reliability, how full the game is, how soon it starts, cost against what they usually pay, court and game type, and whether they have played with the host. It ranks the *For you* feed (blended with the rules so the reasons stay true) and decides who receives a "game near you" alert.

**Abusive text.** Scores chat messages, game notes and bios in English and Roman Urdu, including disguised spellings ("b.h.e.n.c.h.o.d", "sh1t") and insults without swear words, while leaving rough-but-friendly chat alone ("ganda pitch hai"). High scores go to the admin queue.

**Unusual accounts.** Learns what normal behaviour looks like and flags accounts that are far from it: requesting nearly every game, frequent no-shows, many reports or blocks, asking for money in advance, very new accounts. An admin reviews every flag.

**Players like you.** Compares players on sports, levels, free days, usual hours, distance and reliability to suggest similar players, or players who fit a hosted game.

**Quick create.** Understands one typed line like "cricket saturday subah 7 baje 8 a side Model Town".

## How it learned

1. **Simulated Lahore.** Real usage was too small to train on, so we generated a realistic city: 6,000 players with hidden habits, ~340 venues, 40,000 games and about a million decisions to join or not. The habits drive behaviour, with chance added, so the models learn real patterns but cannot be perfect.
2. **Fair testing.** Trained on the first five months, tested on the last month the models never saw; compared against the rule baseline.
3. **Export.** The chosen models are saved as JSON and scored in plain Python on the server, matching scikit-learn to within 3×10⁻⁷.

## How it keeps learning
The app logs what players see and do. Every night a job retrains on real activity together with the simulated base, tests the candidate against the live model on recent real games, and proposes it only if it is better. Replaced models are kept for one-step rollback, and every decision is logged.

## Honest limits
- Until enough real players use the app, the models reflect our assumptions about how people play; the rules always remain as a fallback.
- Safety models never block, hide or suspend anything on their own.
