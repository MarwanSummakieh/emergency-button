# Emergency Button

React Native (Expo) app that sends your location as an emergency alert, finds the nearest responder, and warns you when you enter a danger zone.

Bachelor's project (2022). This repo holds the mobile client only. The backend REST API it calls was a separate service and is not part of this repository.

## Features

- **Accounts**: register and sign in with email and password or with Google, through Firebase Authentication.
- **Emergency button**: pressing it starts a 3-second countdown that can be cancelled. When it runs out, the app sends an alert with the user's GPS location to the backend and confirms with a local notification.
- **Location updates**: while signed in, the app sends the user's location to the backend so responders can be matched.
- **Map**: shows the user's position and the danger zones from the backend as red circles, shows the distance to the nearest responder, and sends a notification when the user enters a danger zone.
- **Respond tab**: a user acting as responder gets incoming alerts and can accept them.
- Push notifications through Expo Notifications.

## Tech stack

Expo SDK 44, React Native 0.64, TypeScript, React Navigation (bottom tabs, stack), Firebase Authentication, `expo-auth-session` (Google sign-in), `expo-location`, `expo-notifications`, `react-native-maps`, `geolib`, `react-native-countdown-circle-timer`.

## Getting started

The app uses native modules (maps, notifications), so it runs in an Expo development build rather than Expo Go.

```bash
npm install
npm run android    # expo run:android, builds and installs the dev client
npm start          # expo start --dev-client
npm run ios        # expo run:ios
```

`launchEmulator.bat` starts an Android emulator named `Pixel_4_API_30` on Windows.

The Firebase project is configured in `firebaseConfig.ts` and `google-services.json`. The backend URL is hardcoded in the components. Both point to services from 2022, so a working setup needs your own Firebase project and a compatible backend.

## Project layout

```text
App.tsx                         Auth context, sign-in flow and navigation root
authentication.ts               Firebase sign-in helpers
firebaseConfig.ts               Firebase app setup
Components/
  SignInPage.tsx, RegisterPage.tsx, GoogleLogin.tsx
  EmergencyButton.tsx           Countdown and alert sending
  MapViewComponent.tsx          Map, danger zones, nearest responder
  Navigation/MainContainer.tsx  Bottom tabs and location updates
  Navigation/Screens/           Emergency, map and responder screens
assets/                         SVG icons as React components
```

## Status

Finished university project, no longer maintained. Built by a team of three; this repo was moved here from the project's team organization.
