<div align="center">

<img src="media/brand/logo.svg" alt="PlayersZWZ" width="120">

# PlayersZWZ

**Pickup sport in your city, on one map.**

Find a game near you, fill your squad, find a court and play: football, cricket, padel, badminton, basketball, tennis and skating, built for Lahore.

[![Download for Android](https://img.shields.io/badge/Android-Download%20APK-C6F432?style=for-the-badge&logo=android&logoColor=black)](https://github.com/pvrplxd/PlayersZWZ/releases/latest)
[![AI report](https://img.shields.io/badge/AI-Model%20report-111111?style=for-the-badge)](docs/reports/model-report.md)
[![Docs](https://img.shields.io/badge/Docs-Architecture-111111?style=for-the-badge)](docs/architecture.md)

Final Year Project · BS Computer Science · University of Central Punjab · Group S26CS024

</div>

---

> **About this repository.** This is the public showcase of PlayersZWZ: what it does, how it is built, how its AI was trained and evaluated, and a build you can install. The application source code is proprietary and kept private. See [License](#license).

## Contents

- [The problem](#the-problem)
- [What PlayersZWZ does](#what-playerszwz-does)
- [Screenshots](#screenshots)
- [AI engine](#ai-engine)
- [Architecture](#architecture)
- [Technology](#technology)
- [Trust and safety](#trust-and-safety)
- [Quality](#quality)
- [Try it](#try-it)
- [Documentation](#documentation)
- [Team](#team)
- [License](#license)

## The problem

Playing a casual game in Lahore usually means a WhatsApp group that is always two players short. People who want to play can't see games near them, hosts can't fill the last spots, nobody knows which courts exist or what they cost, and money changes hands between strangers before anyone has met.

## What PlayersZWZ does

**Find a game.** A live map of open games around you, filtered by sport, time, cost and whether the court is booked. A *For you* feed ranks games by how likely you are to want them, with the reasons shown ("Your sport · Nearby · Free on Sat").

**Host a game.** Pick the kind of game (*We need players*, *Find an opponent team* or *Let's play*), or type it in one line, English or Roman Urdu: *"kal raat 10 baje futsal johar town 10 bande"*, and the form fills itself. Approve requests, keep a waitlist, check players in at the venue and rate the squad at full time.

**Find a place to play.** Every sports place nearby on one list and map, with photos, hours and prices where they are published, and where each fact came from. Contact arenas directly on WhatsApp with a ready message, or by phone. Hosting at an arena fills in the venue and checks your per-player price against the arena's rate.

**Play with people you trust.** Host records (games hosted, show-up rate, rating, late cancellations), *Players like you* suggestions with one-tap invites, squad chat with photos and voice notes, and live game status on the lock screen, Dynamic Island and home-screen widgets.

**Money stays at the ground.** Players pay in cash at the venue. The app never asks for advance payment, and it warns in chat when someone does.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="media/screenshots/explore.png" width="220" alt="Explore map"><br><sub>Explore: games near you</sub></td>
    <td align="center"><img src="media/screenshots/host-game.png" width="220" alt="Host a game"><br><sub>Host a game and quick create</sub></td>
    <td align="center"><img src="media/screenshots/arena.png" width="220" alt="Arena page"><br><sub>Arena page: photos, price, contact</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/screenshots/host-page.png" width="220" alt="Host page"><br><sub>Live host page and squad</sub></td>
    <td align="center"><img src="media/screenshots/chat.png" width="220" alt="Squad chat"><br><sub>Squad chat</sub></td>
    <td align="center"><img src="media/screenshots/live-activity.png" width="220" alt="Live Activity"><br><sub>Lock screen and Dynamic Island</sub></td>
  </tr>
</table>

## AI engine

PlayersZWZ uses its own machine-learning models, trained with scikit-learn, pandas and NumPy. No external AI services are called. Models are trained offline and shipped to the server as small JSON files scored in plain Python.

| Model | Question it answers | Method | Result on held-out data |
|---|---|---|---|
| Join prediction | Will this player ask to join this game? Ranks *For you* and picks who gets "game near you" alerts | Gradient boosting (chosen over logistic regression) | ROC-AUC **0.79** vs **0.69** for the rule baseline; alerts reach **1.3×** more interested players |
| Abusive text | Is this chat message, game note or bio abusive? (English and Roman Urdu) | TF-IDF character n-grams + logistic regression | Precision **0.99**, recall **0.92** |
| Unusual accounts | Does this account behave like a spammer, no-show or scammer? | Isolation forest (unsupervised) | ROC-AUC **0.97** |
| Players like you | Who plays like me, or fits this game? | Cosine similarity on sports, level, schedule and area | — |
| Quick create | What game did the host describe in one line? | Rule- and pattern-based parser | — |

**Data.** The models were first trained on a simulated Lahore built for this project: 6,000 players across 40 neighbourhoods, 40,000 games over six months and about one million "player saw a game" decisions, generated from realistic habits (sports, skill, usual hours, travel range, price sensitivity, friends, reliability) with chance added. No real person is in it. The app logs real activity, and a nightly retraining job learns from it, replacing a live model only when the new one scores better on recent real games. Flags from the safety models go to an admin for review; nothing is blocked automatically.

Full method, results and limits: [AI model report](docs/reports/model-report.md) · [How the AI works](docs/ai-engine.md)

## Architecture

```mermaid
flowchart LR
    subgraph Phone
      APP[Flutter app<br/>iOS 26 · Android]
      WID[Widgets and<br/>Live Activity]
    end
    APP -->|HTTPS, Firebase ID token| API[Flask API<br/>Vercel]
    APP -->|sign-in| AUTH[Firebase Auth]
    APP -->|live game and chat updates| FS[(Cloud Firestore)]
    API --> FS
    API --> ML[Trained models<br/>JSON, plain Python]
    API --> GEO[Geoapify<br/>maps, places, routing]
    API --> OSM[OpenStreetMap data]
    API --> MEDIA[Supabase Storage<br/>photos, voice notes]
    API --> FCM[Firebase Cloud Messaging]
    TRAIN[Training pipeline<br/>scikit-learn] -.->|nightly, only if better| ML
```

Every write goes through the API, which verifies the user's Firebase token and enforces roles, ownership and limits. The app only reads live game and chat state from Firestore under strict security rules. Details: [Architecture](docs/architecture.md).

## Technology

| Layer | Technology |
|---|---|
| Mobile | Flutter (Dart), native iOS 26 Liquid Glass components (Swift), WidgetKit and ActivityKit, Android widgets (Kotlin) |
| Backend | Python, Flask, deployed on Vercel serverless functions |
| Data | Cloud Firestore, Supabase Storage |
| Identity and messaging | Firebase Authentication (email, Google), Firebase Cloud Messaging |
| Maps and places | Geoapify (tiles, geocoding, places, routing), OpenStreetMap |
| Machine learning | scikit-learn, pandas, NumPy; models exported to JSON |
| Quality | Crashlytics, Analytics, automated tests, GitHub Actions |
| Planning | Jira (Scrum, four sprints) |

## Trust and safety

- No payments or advance money in the app; cash at the ground only, with chat warnings and a dedicated report reason.
- Court status is shown as "host confirmed", never as verified by the app.
- Report and block from any profile, game or message; an admin queue for player reports and AI flags.
- Reliability and show-up rates from post-game ratings, with confirmed no-shows only.
- Photos are re-encoded without location data; media links expire.
- Arena facts come only from public sources (the arena's own website, OpenStreetMap), each labelled with its source and date.

## Quality

| Area | Automated checks |
|---|---|
| Backend API | 260+ tests (rules, permissions, validation, AI scoring) |
| Mobile app | 140+ widget and unit tests, static analysis with zero errors |
| Models | Pipeline tests, held-out evaluation, export parity with scikit-learn (≤ 3×10⁻⁷) |

Test strategy: [Testing](docs/testing.md).

## Try it

**Android:** download the latest APK from [Releases](https://github.com/pvrplxd/PlayersZWZ/releases/latest), open it on your phone and allow installs from this source when asked. An internet connection and a Google or email account are needed.

**iOS:** builds are installed directly on test devices by the team; there is no public iOS download.

## Documentation

| Document | What it covers |
|---|---|
| [Features](docs/features.md) | Every screen and flow |
| [Architecture](docs/architecture.md) | Components, data flow, security model |
| [AI engine](docs/ai-engine.md) | How the models work, are trained and improve |
| [AI model report](docs/reports/model-report.md) | Dataset, results, limits |
| [API overview](docs/api-overview.md) | What the backend offers, by area |
| [Testing](docs/testing.md) | How quality is checked |

## Team

**Group S26CS024**, University of Central Punjab

| Member | Focus |
|---|---|
| Waleed Abid | Mobile architecture, backend integration, coordination |
| Afaq Bin Aamir | Frontend, maps, UI/UX |
| Hassan Ahmed | Recommendations, testing, documentation, QA |

**Supervisor / Product Owner:** Mr. Asif Farooq

## License

Copyright © 2026 the PlayersZWZ team. All rights reserved. See [LICENSE.md](LICENSE.md).

PlayersZWZ is a Final Year Project. The design, user interface and source code are proprietary; nothing in this repository may be copied, modified or reused without written permission.

<sub>Map data © OpenStreetMap contributors. Maps by Geoapify.</sub>
