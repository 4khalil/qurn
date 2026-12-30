# Qurn Android wrapper

This is a native Android WebView shell around the supplied compiled Quran Portal website.
It includes an anchored adaptive AdMob banner, Android location permission handling, local asset loading, and WebView back navigation.

- Application ID: `com.dzforma.quran`
- AdMob App ID: `ca-app-pub-0723586826159605~2001001744`
- AdMob banner unit: `ca-app-pub-0723586826159605/8168980965`
- compile/target SDK: 35; min SDK: 23; Java: 17

## Build locally

Install JDK 17, Android SDK platform 35 and build-tools, and Gradle 8.9+.
Create `android/keystore.properties` from `android/keystore.properties.example`, and place the private upload keystore at the configured `storeFile` path. Never commit the keystore or properties file.

From this directory run:

```sh
gradle :app:assembleRelease :app:bundleRelease
```

Outputs are under `app/build/outputs/apk/release/` and `app/build/outputs/bundle/release/`.

The source archive supplied did not include the original frontend source or a complete Android project. The Android wrapper packages the built website from `app/src/main/assets/`; validate all remote API/audio features on a physical device before publishing.
