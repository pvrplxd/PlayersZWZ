# Testing

[← Back to README](../README.md)

| Layer | What is tested | How |
|---|---|---|
| Backend | Validation, permissions and ownership, game lifecycle, waitlists, ratings and reliability, notifications, chat, moderation, arenas, AI scoring and flags | 260+ automated tests with mocked Firebase |
| Mobile | Models and parsers (quick create in Roman Urdu), widgets, live pill and overlays, onboarding (reference images), notifications, location | 140+ Flutter tests and static analysis (zero errors and warnings) |
| Models | Data generation, training, export parity, retraining decisions and rollback | Pipeline tests on small simulated cities; held-out evaluation in the [model report](reports/model-report.md) |
| Devices | Main flows on iPhone (iOS 26) and Android | Manual test passes by the team |

Continuous integration runs the backend, model and mobile checks on every push.
