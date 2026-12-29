<p align="center">
  <img src="blumodify_icon.png" width="132" alt="BluModify icon">
</p>

<h1 align="center">BluModify</h1>

<p align="center">
  Get a reminder when you leave Bluetooth on after disconnecting a device.
</p>

<p align="center">
  <img alt="Android API 27+" src="https://img.shields.io/badge/Android-API%2027%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

You put your headphones away, but Bluetooth stays on. BluModify checks in the background and sends a reminder when you may no longer need it. Tap the notification to open Android’s Bluetooth settings and decide whether to switch it off.

<p align="center">
  <img src="blumodify_app.jpg" width="270" alt="BluModify app screen">
</p>

## Try it

Use a phone with Bluetooth Low Energy and Android API 27 or later. Build with JDK 17 and Android SDK Platform 37.

```sh
./gradlew :app:installDebug
```

Open the app and complete onboarding. Allow the requested Bluetooth and notification permissions so the app can check device state and display reminders.

## How it works

- Jetpack Compose renders the screens from ViewModel state. Hilt provides dependencies.
- WorkManager schedules the checks. [BtWorker](app/src/main/java/com/tomasrepcik/blumodify/bluetooth/worker/BtWorker.kt) supplies the notification text and the link to Bluetooth settings.
- Check the logs in Settings if reminders stop. Some phones restrict background work. [Don’t kill my app!](https://dontkillmyapp.com/) lists device-specific settings.

## Tests

Run the [unit tests](app/src/test) and [device tests](app/src/androidTest) with a connected phone or emulator.

```sh
./gradlew :app:testDebugUnitTest :app:connectedDebugAndroidTest
```

## License

The [MIT license](LICENSE) covers the original app code. Bundled fonts retain their own terms.
