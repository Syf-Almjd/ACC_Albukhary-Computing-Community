# ACC - Albukhary Computing Community

Native Android app for a university computing community: Firebase sign-in, a community hub, and curated gateways to campus resources, events and internships.

[![Java](https://img.shields.io/badge/Java-Android-ED8B00?logo=openjdk&logoColor=white)](https://developer.android.com)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20FCM-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/ACC_Albukhary-Computing-Community)](https://github.com/Syf-Almjd/ACC_Albukhary-Computing-Community/commits)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/ACC_Albukhary-Computing-Community?style=flat)](https://github.com/Syf-Almjd/ACC_Albukhary-Computing-Community/stargazers)

> **Academic / community project.** Built in 2020-2022 for the Albukhary Computing Community (ACC) at Albukhary International University (AIU). It is kept here as a portfolio piece, not as an actively maintained product.

## What it does

ACC is an Android app (package `com.mjd.sci_acc`) that gives community members an account, a news feed, a chat room, a dashboard of university links and a storefront page. Authentication and user profiles are backed by Firebase; most content screens are WebViews pointing at university and community web pages.

## Features

- **Accounts** - email/password registration and login with Firebase Authentication, forgot-password flow, and a profile document per user in Cloud Firestore (`users` collection: name, email, student ID, phone, description).
- **Profile editing** - view and edit the signed-in user's profile data.
- **Bottom-navigation shell** - five fragments (Home, Chat, Dashboard, Store, Account) using an animated bottom bar.
- **Dashboard** - entry points to AIU pages, schools, academic calendar, events, internships, courses and social-business projects.
- **Home / Chat / Store** - WebView-hosted feed, hosted chat room and community store page.
- **Push notifications** - Firebase Cloud Messaging service classes registered in the app.
- **ID text recognition** - an `IDReconize` screen that runs on-device Firebase ML Vision text recognition on a captured image.
- **Connectivity handling** - dedicated "no internet" screen and animated splash screen.

## Demo

Animated walkthroughs of the app are in [`screenshots/`](screenshots).

| | |
|---|---|
| ![Demo 1](screenshots/1.gif) | ![Demo 2](screenshots/2.gif) |
| ![Demo 3](screenshots/3.gif) | ![Demo 4](screenshots/4.gif) |

## Tech stack

| Area | Technology |
|---|---|
| Language | Java |
| Platform | Android (`minSdk 21`, `compileSdk`/`targetSdk 32`), Gradle |
| Backend services | Firebase Authentication, Cloud Firestore, Cloud Storage, Realtime Database, Cloud Messaging |
| ML | Firebase ML Vision (text recognition) |
| UI | AndroidX AppCompat, Material Components, ConstraintLayout, `AnimatedBottomBar` |
| Images | Glide, Picasso |

## Architecture

```mermaid
flowchart TD
    S["SplashScreen"] --> M["MainActivity<br/>auth check"]
    M -->|"signed in"| F["fragmentStart<br/>bottom navigation"]
    M -->|"signed out"| L["Login / Registration"]
    L -->|"FirebaseAuth"| FA[("Firebase Auth")]
    L -->|"create profile"| FS[("Cloud Firestore<br/>users")]
    F --> H["HomeFragment<br/>WebView"]
    F --> C["ChatFragment<br/>WebView"]
    F --> D["dashboardFragment"]
    F --> ST["StoreFragment<br/>WebView"]
    F --> A["AccountFragment<br/>profile, edit"]
    A --> FS
    D --> D1["AIU, schools, calendar"]
    D --> D2["Events, internships, courses"]
    D --> D3["Social projects"]
    F -.-> P["pushNotification<br/>FCM service"]
```

## Project structure

```
app/src/main/java/com/mjd/sci_acc/
├── MainActivity.java          # Auth gate and connectivity check
├── activity/                  # Login, registration, profile edit, splash, ID text recognition, FCM services
│   └── StartAnimation/        # Animated intro screen
├── fragments/                 # Home, Chat, Dashboard, Store, Account
├── Dash/                      # Dashboard destinations (AIU, calendar, events, internships, courses)
├── Events/  adopters/         # List items and adapters
app/src/main/res/              # Layouts, drawables, strings
screenshots/                   # Demo GIFs
```

## Getting started

**Prerequisites:** Android Studio, a recent JDK, and an Android device or emulator.

1. Clone the repository:
   ```bash
   git clone https://github.com/Syf-Almjd/ACC_Albukhary-Computing-Community.git
   ```
2. Open it in Android Studio and let Gradle sync.
3. **Supply your own Firebase project.** The repo contains the original `app/google-services.json` (Firebase client identifiers for the original project). Create your own Firebase project, enable Authentication (email/password), Firestore and Cloud Messaging, register the package name `com.mjd.sci_acc`, and replace `app/google-services.json` with your own file.
4. Run the `app` configuration on a device or emulator.

> The Gradle setup is from 2022 (Android Gradle Plugin 7.1.2, `jcenter()`); it may need dependency updates to build with current Android Studio. This has not been re-verified recently.

## Status and limitations

- Archived coursework / community project; no active development.
- Many screens are WebViews over third-party and university sites, whose content and availability are outside this repo.
- A compiled release bundle (`app/release/app-release.aab`, ~14 MB) is committed to the repository.

## License

Distributed under the [Apache License 2.0](LICENSE).

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
