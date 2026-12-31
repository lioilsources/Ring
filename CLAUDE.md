# Ring

## Účel
CONTACT: mobilní multiplayer hra, kde dva lidé dvěma prsty ovládají sdílený prsten s fyzikou (síla, tření, šťouchnutí, haptika). Flutter + vlastní fyzika v Dartu, realtime přes Supabase Broadcast. Prototyp.

## Build a test
Ze složky `contact/`:
```
flutter pub get
flutter analyze        # gate (CI)
flutter test           # gate (CI)
flutter run -d <device> --dart-define=SUPABASE_URL=… --dart-define=SUPABASE_ANON_KEY=…
```
CI: `.github/workflows/ci.yml` (analyze, test, debug APK).

## Mapa
- `contact/lib/features/game/physics/` `PhysicsWorld`, `RingBody`, `FlickDetector`, `constants.dart` (ladicí konstanty).
- `contact/lib/features/game/rendering/` `GamePainter`, `TorusPainter` (procedurální 3D zlatý torus).
- `contact/lib/features/game/network/` `BroadcastService`, `SyncService` (hostitel posílá `ring_hint`).
- `contact/lib/features/{auth,friends,lobby,sandbox}/` přihlášení, přátelé a pozvánky, místnosti, offline sandbox bez sítě.
- `contact/lib/shared/` `HapticEngine`, `supabase_client.dart`. `contact/lib/app/` router a téma.
- `Prompts/00-PLAN-CONTACT.md` plán (stack, zprávy, DB schéma, fáze).

## Invarianty
- Supabase URL a anon key jen z dart-define (`SUPABASE_URL`, `SUPABASE_ANON_KEY`); výchozí hodnoty v `main.dart` jsou placeholdery. Do gitu nepatří.
- Fyzika je jen v Dartu, bez fyzikálního balíčku, 60 Hz Euler; hostitel je autorita pro polohu prstenu, host jen jemně koriguje (lerp).

## Odchylky
- Repo zatím nemá DB migrace, privacy/support stránky ani ikonu; ostatní konvence appek (Pass, telemetrie) nejsou zavedené.

## Kam dál
`README.md`, `Prompts/00-PLAN-CONTACT.md`.
