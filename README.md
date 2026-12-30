# Little Beaver Tracker

A hands-free baby tracker for busy, tired parents. Log feedings, diaper changes, and measurements by voice ("Emma just had about three ounces of formula") or by hand, keep separate records for each baby, and review the history later — for example at a doctor's visit.

Built for **CS 467 (Capstone), Oregon State University, Fall 2026**.

## Team

| Name | Area |
|---|---|
| Kenneth Sieu | Voice: speech recognition, command parsing, voice screen, hands-free activation |
| Marcos Fabian Cardenas | Core logic: project setup, event types, validation, event service |
| Eitan Gor | Data storage: SQLite schema, persistence, history queries, photos |
| Natasha Ingrid Ritter | UI/UX: screens, navigation, baby profiles, manual entry, edit/delete |

## Features

- **Voice logging** — speak a command; the app saves it and confirms out loud
- **Follow-up questions** — if something's missing ("Which baby is this for?"), the app asks and listens for the answer
- **Feedings** — breast, bottle, or formula, with optional amount (oz or mL) and "about"/approximate amounts
- **Diapers** — pee, poop, or both
- **Measurements** — weight, length, head circumference (stored in metric)
- **Multiple babies** — every event is linked to a baby profile
- **Manual entry, edit, and delete** for any event
- **Works offline** — data is stored locally on the device

## Tech stack

- React Native + Expo (development builds, Expo Router)
- TypeScript
- SQLite (`expo-sqlite`) for local storage
- `expo-speech-recognition` (speech → text) and `expo-speech` (text → speech)
- `react-native-toast-message` for confirmations
- Jest (`jest-expo`) for tests, GitHub Actions for CI

## Getting started

### Requirements

- Node.js and npm
- **iOS:** a Mac with Xcode and CocoaPods (`brew install cocoapods`)
- **Android:** Android Studio, with `ANDROID_HOME` set and an emulator using a **Google Play** system image
- A **physical iPhone** is recommended for anything voice-related — simulator and emulator microphones are unreliable

### Install

```bash
git clone https://github.com/Socramf97/little-beaver-tracker.git
cd little-beaver-tracker
npm install
```

### Run

This app uses native modules (speech recognition, text-to-speech), so it **does not run in Expo Go** — use a development build:

```bash
npx expo run:ios --device     # iPhone (choose your device)
npx expo run:ios              # iOS Simulator
npx expo run:android          # Android emulator or device
```

After the first build, day-to-day you only need:

```bash
npx expo start
```

and open the installed app.

**Rebuild** (`npx expo run:ios --device` / `run:android`) whenever something native changes: a new library with native code, plugins or permissions in `app.json`, or an Expo SDK upgrade. If you changed `app.json`, run `npx expo prebuild --clean` first. Changes to TypeScript only don't need a rebuild.

> iPhone setup (first time): turn on **Developer Mode** (Settings → Privacy & Security) and trust your developer profile (Settings → General → VPN & Device Management). With a free Apple ID, installed builds expire after 7 days — just rebuild.

### Test

```bash
npx jest                      # everything
```

## Privacy

Speech is processed on the device where supported, and no audio is stored. All baby and event data stays in the local SQLite database. Use fictional data during development and testing.
