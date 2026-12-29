# Contributing to optimularm

optimularm is two apps that sync through Firebase: an Android app (`android/`,
Kotlin) and a macOS menu-bar app (`macos/`, Swift). The Firestore schema and
security rules both apps share live in `shared/`.

## Prerequisites

- Git
- For Android: JDK 17 and the Android SDK (Android Studio brings both), plus a
  phone or emulator running Android 7.0 (API 24) or newer, with USB debugging
  on if it is a real phone (`adb devices` should list it)
- For macOS: a Mac with Xcode
- For deploying Firestore rules: the Firebase CLI (`npm install -g firebase-tools`),
  logged in with access to the project

## Clone

```sh
git clone https://github.com/kartinul/optimularm.git
cd optimularm
```

The Android build applies the Google Services plugin, so it needs
`android/app/google-services.json` from the Firebase project. That file is not
in the repo; ask for it, or create your own Firebase project (with Anonymous
auth and Firestore enabled) and use its `google-services.json`. If you use
your own project, deploy the rules from `shared/` to it (see below) so the two
apps can pair.

## Android

```sh
make android-install   # build, install on the connected phone, and launch
make android           # build the debug APK only (android/app/build/outputs/apk/debug/)
make test              # run the unit tests (cd android && ./gradlew test)
```

## macOS

```sh
make mac-install       # build Release, replace /Applications/optimularm.app, and launch it
make mac               # build only, into build/mac
```

`make install` does both. Note that `make mac-install` quits the running copy
first, and the app enables launch-at-login on first run.

## Logs

```sh
make logs              # adb logcat filtered to the optimularm tag
```

## Firebase / Firestore

- Schema: [`shared/firestore-schema.md`](shared/firestore-schema.md) — the
  `pairings`, `settings`, `sleepEvents` and `ratings` documents, and how the
  QR pairing flow works. Read this before changing anything that syncs.
- Rules: [`shared/firestore.rules`](shared/firestore.rules) — only the two
  paired devices (anonymous-auth uids) can read or write a pairing's data.
  `firebase.json` points at this file.
- Deploy rules and auth config:

  ```sh
  make rules           # firebase deploy --only firestore:rules,auth
  ```

If you change the schema, update `shared/firestore-schema.md` and
`shared/firestore.rules` in the same pull request, and keep old app versions
able to read what the new one writes where you can.

## Pull requests

- Keep each pull request to one change, and say how you tested it (which phone
  / macOS version, and whether pairing still worked if you touched sync).
- Run `make test` before opening a pull request that touches Android code.
