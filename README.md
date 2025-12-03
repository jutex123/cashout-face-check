# cashout-face-check

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- One reference photo against one live capture
- Liveness is checked before the match
- Clear reason when it fails
- No gallery, no database

**Unreleased** — planned

- Show the reason as a coloured chip instead of plain text
- Optional second attempt before failing
- Export the last result as JSON
- Compare against the front-camera preview instead of a still

## About

Compares a live capture with one reference photo for the customer and says pass or fail, with the reason. A village banking agent confirms a customer on the handset before paying out cash.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## Getting started

- **SDK:** `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Sync Gradle in Android Studio (JDK 17).
- **Device:** Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- **Try it:** Pick a reference photo and a live photo; the result shows up under the buttons.

## Links

This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.
