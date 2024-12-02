# Car rental handover: guided enrolment

A guided capture screen that coaches the driver into a good enrolment photo before saving them.

Usable as a starting point; not hardened for production.

## Recipes

### 1. Run it

1. `app/libs/` needs the FaceOnLive aar (plus the capture module for the guided screen); it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Plug in an arm64 phone and run the `app` configuration.
5. Tap *Start enrolment*, follow the oval, then fill in the name and the booking ref on the review panel.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.82 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own driver flow

At handover the desk compares the person collecting the car with the booking photo. Change the strings and the decision callback; the engine calls stay the same. Sunglasses on the forecourt are a classic failure. Ask people to take them off before the capture, not after the miss.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android
