# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run Commands

```bash
flutter run                    # Run the app (debug mode)
flutter build apk              # Build Android APK
flutter build ios              # Build iOS
flutter test                   # Run all tests
flutter test test/widget_test.dart  # Run a single test file
flutter analyze                # Run static analysis (uses flutter_lints)
flutter gen-l10n               # Regenerate localization files from ARB
```

## Architecture

**Super Farmer** is a Flutter implementation of the board game "Super Farmer" (aka "Super Farmer / Hodowla"). Players breed animals by rolling dice and trade to collect one of each farm animal to win.

### State Management — Riverpod

All state lives in `lib/providers/` using `StateNotifierProvider`:

- **gameProvider** — Core game loop: players, bank, dice rolls, breeding, fox/wolf attacks, win detection. Accepts an optional `Random` parameter for deterministic testing.
- **settingsProvider** — Multiple providers: `themeProvider`, `languageProvider`, `gameSettingsProvider`, `playerSetupProvider`. All persist to SharedPreferences.
- **achievementProvider** — 10 achievements with single-step and multi-step unlock tracking, JSON-persisted.
- **premiumProvider** — IAP premium state.
- **statsProvider** / **replayProvider** — Game history and replay recording/playback.

Widgets extend `ConsumerWidget` or `ConsumerStatefulWidget` and use `ref.watch()` / `ref.read()`.

### Routing — GoRouter

Defined in `lib/router.dart`. Uses a `ShellRoute` with `AppShell` (bottom nav) wrapping all routes. Routes: `/home`, `/game`, `/rules`, `/stats`, `/achievements`, `/replay/:id`.

### Models

Plain Dart classes in `lib/models/` with manual `copyWith()` for immutability. No code generation (no freezed/json_serializable). Key types: `Animal` (enum), `PlayerHerd`, `GameState`, `DiceRollResult`, `Exchange`, `AiStrategy`.

### Services

`lib/services/` — `AudioService` (audioplayers + haptics), `AdService` (Google Mobile Ads), `PurchaseService` (in_app_purchase). Registered as Riverpod providers.

### Localization

English and Polish via ARB files in `lib/l10n/`. Config in `l10n.yaml`. Run `flutter gen-l10n` after editing `.arb` files. Generated output goes to `lib/l10n/app_localizations*.dart`.

### Game Logic

- **Dice**: Green die (rabbit×6, lamb×3, pig×2, cow, horse, wolf) + Red die (rabbit×6, lamb×2, pig×3, horse, fox)
- **Breeding**: `floor((owned + rolled) / 2)` gained per animal, capped by bank supply
- **Attacks**: Fox takes all rabbits (small dog protects), Wolf takes everything except horse & small dog (big dog protects)
- **Win condition**: Own ≥1 of each farm animal (rabbit, lamb, pig, cow, horse)
- **AI**: Three difficulty levels (Easy=random, Medium=smart trades, Hard=optimal) in `ai_strategy.dart`

### Testing

Tests in `test/` use `flutter_test` with Riverpod provider overrides. `FixedRandom` class provides deterministic dice rolls. Test files cover widgets, achievements, replays, premium, themes, and localization.
