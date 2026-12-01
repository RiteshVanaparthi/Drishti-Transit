# Drishti-Transit

**Drishti-Transit (दृष्टि — "sight")** is a cross-platform Flutter prototype that demonstrates how public-transit fleets could support road-incident reporting and municipal response. It pairs a desktop-friendly command centre with an Android field-crew app for viewing simulated alerts, assigning work, verifying defects, and tracking resolutions.

> This is a demonstration, not a deployed transit system: bus locations and detections are simulated locally. The app does not connect to real buses or cameras, run an ML model, save data between launches, or synchronize actions between devices. The live map loads OpenStreetMap tiles and therefore needs an internet connection.

## What it does

- **Simulated incident feed** — potholes, road fractures, faded/invisible sign boards, congestion, pedestrian-risk clusters, and number-plate captures from simulated buses (`PB-01` … `PB-12`), each with a confidence score and severity class.
- **Command-centre dock** — three operational views (`Command`, `Edge`, `Insight`) that model how a real command centre would triage a city corridor in real time.
- **Live map** — `flutter_map` bus positions, incident pins with confidence chips, moving vehicle glow halos, geo-heat overlays, and city-grid ripple pulses.
- **Corridor analytics** — per-corridor health scores, congestion series charts, OD (origin–destination) desk counts, and fleet/coverage KPIs.
- **Prototype workflow** — demo events, manual field reports, assignment, verification, and resolution are held in memory for the current app session.

## Stack

- **Flutter 3.47 / Dart 3.13** (stable), `Material 3`
- **Routing:** `go_router` with custom `CustomTransitionPage` scene transitions
- **Maps:** `flutter_map` / `latlong2`
- **Charts:** `fl_chart`
- **State:** `provider` (+ `ChangeNotifier` command centre), `ValueNotifier` streams for live telemetry
- **Design system:** bespoke tokens (`Drishti Palette`, `Mo` motion, `AppText`/`monoTxt` typography, glyph set) with a scifi command-centre aesthetic

## Screens

| Route | File | Purpose |
|---|---|---|
| Web `/` | `lib/screens/web/command_room_shell.dart` | Command-centre map, dispatch, analytics, audit, and settings views |
| Android `/` | `lib/screens/mobile/field_crew_shell.dart` | Field crew route, verification, work log, and settings |

## Getting started

```bash
flutter pub get
flutter run            # pick your device/emulator
flutter build apk      # Android
flutter test           # widget tests
```

## Releases

Every push to `main` runs analysis and tests, then builds and deploys the web app to GitHub Pages. Push a version tag such as `v1.0.8`, or run the workflow manually, to build an Android APK and publish it with a SHA-256 checksum on GitHub Releases. Ordinary pushes to `main` do not create releases.

- **Android:** download the APK from [GitHub Releases](https://github.com/RiteshVanaparthi/drishti-transit/releases/latest).
- **Web on mobile or desktop:** open the [hosted web app](https://riteshvanaparthi.github.io/drishti-transit/).
- Android may ask you to allow installation from your browser or file manager. This prototype APK is for testing, not Play Store distribution.

## Project layout

```
lib/
  app/            app-wide bootstrapping, theme, and design tokens
  core/           command centre, models, and telemetry simulation
  router/         go_router configuration
  screens/        command-centre and field-crew screens
  ui/             maps, navigation, and shared UI
```

*Drishti-Transit interactive prototype.*  
