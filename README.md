# 🎰 LuckyDraw — Flutter App (Android + iOS)

> **Build error fixed:** Full Android v2 embedding + all native files included.

---

## ⚡ Quick Start

```bash
cd luckydraw
flutter pub get
flutter run           # picks connected device automatically
```

---

## 🔧 Why the "v1 embedding deleted" Error Happens & How It's Fixed

### Root Cause
Flutter removed Android v1 embedding in Flutter 3.x. Projects fail when:
1. `MainActivity` extends `FlutterActivity` from the OLD path (`io.flutter.app.FlutterActivity`)
2. `flutterEmbedding` meta-data is missing from `AndroidManifest.xml`
3. `AndroidManifest.xml` registers `GeneratedPluginRegistrant` manually
4. `build.gradle` uses old plugin apply syntax

### Permanent Fix Applied in This Project

| File | What was fixed |
|------|---------------|
| `MainActivity.kt` | Extends `io.flutter.embedding.android.FlutterActivity` (v2) |
| `AndroidManifest.xml` | Has `<meta-data android:name="flutterEmbedding" android:value="2"/>` |
| `AndroidManifest.xml` | No manual `GeneratedPluginRegistrant` reference |
| `android/build.gradle` | Uses AGP 8.1.0 + Kotlin 1.9.10 |
| `android/settings.gradle` | Uses `dev.flutter.flutter-plugin-loader` (modern style) |
| `app/build.gradle` | Plugin apply order: android → kotlin → flutter (correct order) |
| `gradle-wrapper.properties` | Gradle 8.3 (compatible with AGP 8.1) |

### The Golden Rules (apply to every new Flutter project)

```kotlin
// ✅ CORRECT — v2 embedding
import io.flutter.embedding.android.FlutterActivity
class MainActivity : FlutterActivity()

// ❌ WRONG — deleted v1 embedding
import io.flutter.app.FlutterActivity
class MainActivity : FlutterActivity() {
    override fun onCreate(...) {
        GeneratedPluginRegistrant.registerWith(this) // ← this is v1, DELETED
    }
}
```

```xml
<!-- ✅ REQUIRED in AndroidManifest.xml -->
<meta-data
    android:name="flutterEmbedding"
    android:value="2"/>
```

---

## 📂 Project Structure

```
luckydraw/
├── lib/
│   ├── main.dart                    # MultiProvider entry point
│   ├── models/
│   │   ├── user_model.dart
│   │   ├── ticket_model.dart
│   │   └── result_model.dart
│   ├── database/
│   │   └── database_helper.dart     # SQLite singleton
│   ├── providers/
│   │   ├── auth_provider.dart       # Login/Register/Logout
│   │   ├── ticket_provider.dart     # Buy ticket, win check
│   │   └── results_provider.dart    # Draw results
│   ├── screens/
│   │   ├── login_screen.dart
│   │   ├── register_screen.dart
│   │   ├── home_screen.dart         # Number picker
│   │   ├── results_screen.dart
│   │   └── profile_screen.dart
│   ├── widgets/
│   │   └── number_ball.dart
│   └── utils/
│       └── app_theme.dart
│
├── android/
│   ├── app/
│   │   ├── build.gradle             # AGP 8.1, correct plugin order
│   │   └── src/main/
│   │       ├── AndroidManifest.xml  # v2 embedding meta-data ✅
│   │       ├── kotlin/com/example/luckydraw/
│   │       │   └── MainActivity.kt  # FlutterActivity v2 ✅
│   │       └── res/
│   │           ├── drawable/launch_background.xml
│   │           ├── mipmap-*/ic_launcher.png
│   │           └── values/styles.xml
│   ├── build.gradle                 # Root gradle
│   ├── settings.gradle              # flutter-plugin-loader
│   ├── gradle.properties            # AndroidX, Jetifier
│   └── gradle/wrapper/
│       └── gradle-wrapper.properties  # Gradle 8.3
│
├── ios/
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   └── Info.plist
│   ├── Runner.xcodeproj/
│   └── Podfile                      # iOS 12.0+
│
└── pubspec.yaml
```

---

## 🗄️ SQLite Database Schema

```
users               tickets              results
──────────          ──────────           ──────────
id (PK)             id (PK)              id (PK)
name                user_id (FK)         winning_numbers
email (UNIQUE)      numbers              draw_date
phone               purchase_date        jackpot_amount
password (SHA-256)  draw_date            total_winners
wallet_balance      status
created_at          prize_amount

wallet_transactions
───────────────────
id (PK)
user_id (FK)
amount
type (debit/credit)
description
date
```

---

## 🚀 Build Commands

```bash
# Debug run
flutter run -d android
flutter run -d ios          # Mac + Xcode only

# Release builds
flutter build apk --release                    # Android APK
flutter build appbundle --release              # Google Play AAB
flutter build ios --release --no-codesign      # iOS (Mac only)

# Clean build (if issues)
flutter clean && flutter pub get && flutter run
```

---

## 📦 Dependencies

```yaml
provider: ^6.1.1        # State management
sqflite: ^2.3.0         # SQLite (Android + iOS)
path: ^1.8.3
crypto: ^3.0.3          # SHA-256 password hashing
intl: ^0.19.0           # Date formatting
shared_preferences: ^2.2.2
```

---

## 🏆 Prize Table

| Matches | Prize |
|---------|-------|
| 5/5 | Jackpot (\$5,000,000) |
| 4/5 | \$10,000 |
| 3/5 | \$500 |
| 2/5 | \$50 |
| 0–1/5 | No win |

---

*New accounts automatically receive \$125.00 welcome bonus.*
