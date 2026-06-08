# 🔧 Build Error Fix Notes

## Error: "AGP 9+ only reads new DSL interface"

### Why this happens
Flutter's Gradle plugin currently writes config using the **old DSL** format.
When your Android Studio / Gradle installs AGP 9+, it rejects the old DSL by default.

### Fix applied — 3 changes

#### 1. `android/gradle.properties`
```properties
# THIS LINE IS THE KEY FIX:
android.newDsl=false
```
This tells AGP 9 to keep accepting the old DSL that Flutter's plugin writes.

#### 2. `android/app/build.gradle` — hard-coded SDK versions
```groovy
// WRONG — flutter.compileSdkVersion breaks under AGP 9 new DSL
compileSdk flutter.compileSdkVersion  

// CORRECT — hard-coded values always work
compileSdk 35
minSdk 21
targetSdk 35
```

#### 3. `android/gradle/wrapper/gradle-wrapper.properties`
```properties
# Gradle 8.10.2 — compatible with AGP 8.7.x
distributionUrl=https\://services.gradle.org/distributions/gradle-8.10.2-all.zip
```

#### 4. `android/settings.gradle` — AGP version pinned to 8.7.3
```groovy
id "com.android.application" version "8.7.3" apply false
```
AGP 8.7.3 is the latest stable version that Flutter fully supports.

---

## Compatibility Matrix (as of 2025)

| Flutter | AGP | Gradle | Kotlin | Java |
|---------|-----|--------|--------|------|
| 3.24+ | 8.7.x | 8.10.x | 2.1.0 | 17 |
| 3.19–3.23 | 8.1–8.3 | 8.3–8.7 | 1.9.x | 17 |
| 3.13–3.18 | 7.4–8.0 | 7.6–8.2 | 1.8.x | 11 |

---

## If you still get errors

```bash
# 1. Clean everything
flutter clean
cd android && ./gradlew clean && cd ..

# 2. Re-fetch dependencies
flutter pub get

# 3. Run again
flutter run -d android
```
