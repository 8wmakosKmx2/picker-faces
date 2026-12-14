# Warehouse shift login (enrol and identify)

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- Enrol and identify entirely on the device
- Quality and duplicate checks on enrolment
- Liveness-gated 1:N search
- Delete one or clear everything

**Unreleased** — planned

- Edit name and note in place
- Search and page through the gallery
- Bulk import from a folder of photos
- Show the top three candidates, not only the best

## About

Keeps a small on-device gallery of pickers: enrol someone once, then ask who is this for any photo. Workers start a shift on a shared handheld by showing their face rather than typing a badge number.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## Getting started

`app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`). Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## Links

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
