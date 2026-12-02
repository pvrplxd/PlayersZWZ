# API overview

[← Back to README](../README.md)

A REST API (about 100 endpoints) behind Firebase authentication. Every request carries the user's Firebase ID token; responses are JSON with clear error codes.

| Area | What it covers |
|---|---|
| Account and profile | Session, profile, sports, roles, levels, availability, home/live location, photo, username check |
| Games | Create, edit, cancel, open games nearby, details, my games, join, waitlist, requests, squad, check-in, end game, invites |
| Recommendations and AI | *For you* ranking, players like you, suggested players for a game |
| Ratings | Post-game ratings, Player of the Match, reliability |
| Places | Nearby places, place details, photos, reports, saved places |
| Chat | Direct and game chats, messages, media, reactions, edits, read state, typing, mute, report |
| Notifications | Inbox, read state, delete, device registration, settings |
| Safety | Reports, blocks, account deletion |
| Maps | Geocoding, places and routing proxies, landmarks |
| Admin | Player reports, AI flags, arena info and reports |
| Jobs | Daily maintenance (secured) |
| Public pages | Privacy policy, terms, account deletion, shared game links |
