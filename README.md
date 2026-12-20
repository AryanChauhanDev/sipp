<div align="center">

<img src="assets/icon.png" alt="Sipp app icon" width="128" />

# Sipp

**Hydration tracking for iPhone, Android and desktop.**

[▶ Preview on the web](https://aryanchauhandev.github.io/sipp/) · [Features](#features) · [Architecture](#architecture) · [Run locally](#run-locally)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)

<img src="https://skillicons.dev/icons?i=ts,react,apple,androidstudio&theme=dark" alt="TypeScript, React, Apple and Android Studio" height="40" />

</div>

<p align="center">
  <img src="docs/screenshots/sipp-today.png" alt="Sipp Today screen with liquid hydration dashboard" width="260" />
  <img src="docs/screenshots/sipp-drink.png" alt="Sipp drink logging screen" width="260" />
  <img src="docs/screenshots/sipp-insights.png" alt="Sipp Insights screen with intake history" width="260" />
</p>

<p align="center"><em>Today · Log a drink · Insights — genuine native screenshots.</em></p>

## Install the web app

Open Sipp in Safari and use Share → Add to Home Screen, or use Install app in Chrome. Launch once online to cache the app. Use JSON export and restore to transfer your data between browsers or devices. Smart web reminders require the app to be open. Calendar downloads create independent fixed alerts. Native widgets and Live Activities require a native build.

Run `npm run build:pwa` to generate the GitHub Pages deployment under `dist` for the `/sipp/` base path. The Pages workflow publishes this directory with the privacy and support pages.

## Architecture

<p align="center">
  <img src="assets/architecture.png" alt="Sipp architecture: Expo UI with Skia liquid dashboard, hydration state, local storage, reminders and iOS Live Activity" width="100%" />
</p>

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/sipp-today.png" alt="Today" width="240" /><br /><strong>Today</strong><br />Liquid goal dashboard</td>
    <td align="center"><img src="docs/screenshots/sipp-drink.png" alt="Log a drink" width="240" /><br /><strong>Log a drink</strong><br />Quick amounts and pour</td>
    <td align="center"><img src="docs/screenshots/sipp-insights.png" alt="Insights" width="240" /><br /><strong>Insights</strong><br />History and streaks</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/sipp-garden.png" alt="Garden" width="240" /><br /><strong>Garden</strong><br />Progress plants</td>
    <td align="center"><img src="docs/screenshots/sipp-logs.png" alt="Logs" width="240" /><br /><strong>Logs</strong><br />Timestamped entries</td>
    <td align="center"><img src="docs/screenshots/sipp-settings.png" alt="Settings" width="240" /><br /><strong>Settings</strong><br />Goals and reminders</td>
  </tr>
</table>

### On iPhone

<p align="center">
  <img src="docs/screenshots/ios-home.png" alt="Sipp widget on the iOS Home Screen" width="260" />
  <img src="docs/screenshots/ios-dynamic-island.png" alt="Sipp Live Activity in the Dynamic Island" width="260" />
  <img src="docs/screenshots/ios-dynamic-island-expanded.png" alt="Expanded Sipp Live Activity" width="260" />
</p>

<p align="center"><em>Home Screen widget · Dynamic Island Live Activity · Expanded view.</em></p>

## Features

### Hydration tracking

- Set a daily intake goal and record timestamped drinks.
- Track actual millilitres for water, milk, electrolyte drinks, tea, coffee and soft drinks. Nutrient estimates scale with the amount logged. See [serving references](docs/support.html).
- Select a quick amount or hold the water button to pour.
- Review the timeline in Insights, expand a drink for details and remove incorrect entries.
- Grow Pip’s garden with daily progress and follow weekly and monthly plants.
- Export and restore Sipp data with a JSON backup.
- Calculate goal progress and streaks from locally stored history.

### Liquid motion and interaction

- Dual-layer Skia wave visualization follows daily goal progress.
- Gyroscope input adds a subtle liquid tilt on supported hardware; the UI falls back when a sensor is unavailable.
- Reanimated motion drives the display and rolling intake counters.
- Bubbles and goal-completion effects add feedback to water logging and progress.
- Haptic feedback accompanies supported interactions.

### History and preferences

- View seven-day and 30-day intake summaries, averages, and streak information.
- Choose a daily goal, reminder interval, quiet hours, auto-pause preference, and light or OLED-dark theme.
- Persist local hydration data and preferences with MMKV through a typed Zustand store.

## Technology and structure

- Expo and React Native with TypeScript
- Expo Router
- React Native Skia for liquid graphics and charts
- Reanimated and Gesture Handler
- Expo Sensors and Haptics
- MMKV-backed Zustand persistence
- Local reminders, ActivityKit and WidgetKit

The application uses Expo's prebuild workflow. Native projects are generated from app.config.ts and config plugins; keep native configuration changes in those sources so prebuild remains reproducible.

## Requirements

- Node.js compatible with the Expo SDK declared in package.json
- npm
- Android Studio and Android SDK for local Android builds
- Xcode and CocoaPods for local iOS builds on macOS
- A development build for native modules; Expo Go does not include the complete native dependency set

## Run locally

~~~bash
git clone https://github.com/AryanChauhanDev/sipp.git
cd sipp
npm ci
npx expo install --check
npx expo prebuild
~~~

Run on an available platform:

~~~bash
npx expo run:android
npx expo run:ios
~~~

On iOS, the second command requires macOS with Xcode installed and configured. A simulator or device is needed for interaction testing. Do not edit generated native projects as the only source of a configuration change; update app.config.ts or the relevant config plugin and regenerate.

## Verification

The repository provides these checks:

~~~bash
npx tsc --noEmit
npm test
npx expo export --platform ios
~~~

Run each check against the current revision and report its actual output. Static type checks, prebuild, and JavaScript bundle export do not verify native sensor behavior, notification delivery, or a clean runtime on a physical device. A simulator/device smoke test is still required for release readiness.

## Build profiles

The EAS configuration defines development and preview Android APK profiles, plus production Android App Bundle and iOS store build targets. For example:

~~~bash
npx eas-cli build --profile development --platform android
npx eas-cli build --profile preview --platform android
npx eas-cli build --profile production --platform all
~~~

A successful cloud build also depends on EAS account access and Android/iOS signing credentials. Review the current eas.json before requesting a build.

## Roadmap and known limits

- Alerts follow system permissions, sound settings and Focus. Test delivery on the target device.
- Personal Team builds lack shared App Group storage. The standalone widget provides a quick link while the Live Activity receives updates from Sipp.
- HealthKit and Health Connect are future integrations, not implemented health sync.
- Simulator/device interaction testing remains necessary for gyroscope fallback, haptics, navigation, persistence, and native startup.
- Intake calculations are wellness tracking aids and should not be treated as medical advice.

## Contributing

Focused fixes, accessibility improvements, documentation, and device verification are welcome.

1. Reproduce the issue on a named platform and build type.
2. Keep data calculations and time-zone behavior covered with tests.
3. Preserve Expo config-plugin and prebuild reproducibility.
4. Avoid logging sensitive user health or routine data.
5. In pull requests, list the platform, commands, and device/simulator checks actually run.

---

<div align="center">

Built with care for everyday hydration habits.

</div>
