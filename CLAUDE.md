# Ring — CLAUDE.md

## Overview

Flutter multiplayer touch game (`contact`). Two players each control a finger on a shared ring with real-time physics. Force, friction, nudges, and haptic feedback synced via Supabase Realtime Broadcast (~20-50ms latency).

Flutter app lives in `contact/` subdirectory.

## Commands

```bash
cd contact
flutter pub get
flutter run -d ios
flutter run -d android
flutter build ios
flutter build apk
flutter analyze
```

## Architecture

```
contact/lib/
├── main.dart
├── app/
│   ├── router.dart          # Go router setup
│   └── theme.dart
└── features/
    ├── auth/                # Apple Sign In + magic link (Supabase Auth)
    ├── friends/             # Friend list, invite system
    ├── game/                # Core game — physics loop, rendering, input
    ├── lobby/               # Match setup, waiting room
    └── sandbox/             # Local physics sandbox (no network)
```

## Physics

- Custom Dart physics engine, 60Hz Euler integration
- Ring: two finger positions with mass, velocity, friction
- Force sync: each device sends own finger state → Supabase Broadcast → other device applies
- Haptic intensity derived from opponent's resistance force

## Supabase

- **Auth**: Apple Sign In + magic link
- **Realtime Broadcast**: finger position + force (~20-50ms latency)
- **DB**: user profiles, match history

## Env / Config

Supabase URL and anon key configured in `contact/lib/` (check `core/` or environment). Not committed.
