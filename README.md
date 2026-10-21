# Android Buyer and Seller Apps - Milestone 2

Archived Android Studio submissions for a buyer/seller shopping application. The Kotlin projects use Firebase for account registration, shop and product data, shopping carts, profiles, and uploaded images. This repository preserves the milestone 2 code and screenshots, plus a separate archive of milestone 3 screenshots. The milestone 2 order screens are placeholders rather than a completed ordering workflow.

## What is implemented

- Email/password registration and sign-in with Firebase Authentication.
- Seller product creation, editing, deletion, image upload, and catalog display.
- Seller shop profiles and buyer profile editing with uploaded images.
- Buyer shop browsing, product selection, cart quantity controls, and cart totals with a 5% addition.
- Firebase Realtime Database listeners for shop, product, profile, and cart data.

The buyer's `order.kt` activity only loads its layout. The seller's `OrderFragment.kt` is a template fragment; do not expect order acceptance or delivery tracking from these archived submissions.

## Repository structure

| Path | Contents |
| --- | --- |
| [mile2/buyersubmit.zip](mile2/buyersubmit.zip) | Android project rooted at `buyer/`, including source, resources, Gradle wrapper, Firebase client configuration, and a nested project snapshot. |
| [mile2/sellersubmit.zip](mile2/sellersubmit.zip) | Android project rooted at `seller/`, including source, resources, Gradle wrapper, Firebase client configuration, and additional ZIP snapshots. |
| [mile2photos/](mile2photos/) | Five saved JPG/PNG screenshots. |
| [mile3.rar](mile3.rar) | Five JPG screenshots under `mile3/`; this archive does not contain another application source project. |

Within each extracted app, Kotlin code is under `app/src/main/java/com/example/signaling/`, XML layouts and assets are under `app/src/main/res/`, and Firebase configuration is in `app/google-services.json`.

## Requirements

Both archived projects specify Gradle **8.0**, Android Gradle Plugin **8.0.0**, Kotlin **1.9.0**, compile/target SDK **34**, and minimum SDK **23**. Java and Kotlin compilation target **1.8**. Use Android Studio, SDK 34, and a JDK compatible with the configured Android Gradle Plugin; the build JDK is not separately pinned.

To use the Firebase-backed screens, configure email/password Authentication, Realtime Database, and Cloud Storage in your own Firebase project. Supply matching `app/google-services.json` files for the buyer and seller projects and use the same backend for both. Backend data and Database/Storage rules are not included.

The source accesses nodes including `buyers`, `sellers info`, and `sellers`. Create a seller account and product catalog to supply data for buyer browsing. The seller's shop model also includes the entered password when written to the database; review that behavior before using real accounts.

## Extract, build, and run

From the repository root in PowerShell:

```powershell
Expand-Archive -LiteralPath .\mile2\buyersubmit.zip -DestinationPath .\unpacked
Expand-Archive -LiteralPath .\mile2\sellersubmit.zip -DestinationPath .\unpacked
Set-Location .\unpacked\buyer
.\gradlew.bat assembleDebug
Set-Location ..\seller
.\gradlew.bat assembleDebug
```

Open `unpacked/buyer/` and `unpacked/seller/` separately in Android Studio, sync Gradle, configure Firebase, and run the `app` configuration on an Android device or emulator. On a POSIX shell, extract the ZIPs and use `sh gradlew assembleDebug` from each project directory. A successful build produces `app/build/outputs/apk/debug/app-debug.apk` inside the corresponding project.

Both submissions use application ID `com.example.signaling`, so use separate devices/emulators to test them together. Installing one on the same device uses the same package identity as the other. There is no top-level Gradle project until the submissions are extracted.

## Saved outputs

View the [milestone 2 screenshots](mile2photos/) directly, or unpack [mile3.rar](mile3.rar) with a RAR-capable extractor to inspect the later screenshots. No release APK or complete backend environment is supplied.

## Tech stack

Kotlin, Android XML layouts, AndroidX, Material Components, RecyclerView, ViewPager, Gradle Kotlin DSL, Firebase Authentication, Firebase Realtime Database, and Firebase Cloud Storage.

## Author

Abdelrahman Darwish ([GitHub @darwish012](https://github.com/darwish012)).
