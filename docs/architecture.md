# Architecture

[← Back to README](../README.md)

## Overview

| Component | Role |
|---|---|
| Mobile app (Flutter) | iOS 26 and Android client. Native Liquid Glass controls, Live Activity and widgets on iOS; widgets and ongoing notifications on Android. |
| API (Flask on Vercel) | The only writer of product data. Verifies Firebase ID tokens, enforces roles, ownership, rate limits and validation. |
| Cloud Firestore | Users, profiles, games, participants, chats, notifications, arena info, interaction events, AI flags. |
| Firebase Authentication | Email and Google sign-in. |
| Firebase Cloud Messaging | Push alerts (Android; iOS uses in-app and local alerts on the free developer account). |
| Supabase Storage | Private bucket for chat photos, voice notes and cached arena photos; members get short-lived signed links. |
| Geoapify + OpenStreetMap | Map tiles, geocoding, nearby places and routing, proxied through the API so keys stay on the server. |
| Trained models | JSON files inside the API, scored in plain Python (no ML libraries at runtime). |
| Training pipeline | scikit-learn, pandas and NumPy, run offline and nightly; ships a model only when it beats the live one. |

## Request flow

```mermaid
sequenceDiagram
    participant App
    participant Auth as Firebase Auth
    participant API as Flask API
    participant DB as Firestore
    App->>Auth: sign in
    Auth-->>App: ID token
    App->>API: request + Bearer token
    API->>Auth: verify token
    API->>DB: read / write (rules, ownership, limits)
    API-->>App: JSON
    DB-->>App: live updates (open game, chat) under security rules
```

## Security model
- Clients never write product data directly; Firestore rules deny writes and allow only narrow live reads (a game you open, your own chats).
- Every endpoint needs a verified Firebase token; admin endpoints check the admin role on the server.
- Per-user rate limits stored in Firestore hold across serverless instances.
- Third-party keys (maps, storage) live on the server; the app receives only what it must display.
- Uploaded photos are re-encoded (metadata and GPS removed); arena websites are fetched with private-network protection and robots.txt respected.

## Scheduled work
A daily job settles waitlists, rolls weekly games, cleans expired data, refreshes arena information and flags unusual accounts for admin review. A nightly job retrains the models.
