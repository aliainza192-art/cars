# Ultimate RC Racing — Android
Android WebView wrapper for the supplied self-contained browser game.

## Required asset
The complete game source must be placed at `app/src/main/assets/game.html`.
The Actions workflow checks for this file and refuses to publish an incomplete APK.

## Build
Run `gradle assembleDebug` or use Android Studio. Output:
`app/build/outputs/apk/debug/app-debug.apk`.

Landscape immersive mode, JavaScript and DOM storage are enabled.