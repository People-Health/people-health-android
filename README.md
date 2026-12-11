# People Health — Mobile Application

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

The Flutter mobile component of People Health, a collaborative academic healthcare software project.

## Overview

People Health explores how integrated applications can connect users with healthcare information, professionals and services. This repository focuses on the mobile client within the broader system.

The project provides practical experience in mobile interface development, application navigation and communication between client and backend components.

## Technical scope

- Flutter application with a Material interface and login entry screen.
- HTTP, WebSocket and location packages declared for backend communication and device location integration.
- Android and iOS project scaffolding, with Android as the primary target indicated by the repository name.
- Separate application source, platform configuration and test directories.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Flutter | Mobile application framework |
| Dart | Application programming language |
| `http` | HTTP client communication |
| `web_socket_channel` | WebSocket communication |
| `location` | Device location access |
| `flutter_test` | Flutter testing framework dependency |

## Project structure

```text
.
├── android/             # Android platform project
├── ios/                 # iOS platform project
├── lib/                 # Dart application source
│   └── main.dart        # Application entry point
├── test/                # Test directory
└── pubspec.yaml         # Dependencies and SDK constraints
```

## Getting started

Install Flutter with a compatible Dart SDK (the project declares Dart >=3.1.4 and <4.0.0), an Android emulator or physical device, and Git.

```bash
git clone -b develop https://github.com/People-Health/people-health-android.git
cd people-health-android
flutter pub get
flutter run
```

Use `flutter doctor` to diagnose local tooling issues. Full integration may require a running backend, appropriate network endpoints and device permissions. Review the application configuration before testing.

## Related project

Explore the [People Health organization](https://github.com/People-Health) for related components of the collaborative project.

## Project status and future improvements

Academic prototype. Possible improvements include documented backend configuration, automated integration tests, accessibility reviews and a clearer demonstration of the available user flows.

Use synthetic data for demonstrations; this repository does not establish clinical readiness or compliance for handling real patient data.
