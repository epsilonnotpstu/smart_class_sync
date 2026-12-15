# Smart Class Sync (initial scaffold)

The starting scaffold for **Smart Class Sync**, a Flutter + Firebase class-coordination app with admin, teacher and student roles.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.8.1-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-dependencies-FFCA28?logo=firebase&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

## Overview

This repository is the **first iteration** of Smart Class Sync. It contains only the planned project layout:

- `lib/main.dart` is still the default Flutter counter demo.
- The Firebase and state-management packages are declared in `pubspec.yaml`, but Firebase is not initialized yet.
- The planned models, screens and services exist as **empty placeholder files**.

The same layout (`models/user_model.dart`, `screens/{admin,student,teacher}/`, `services/auth_service.dart`) is filled in by the later repositories:

| Repository | Stage |
| --- | --- |
| **smart_class_sync** (this repo) | Scaffold: template app plus empty placeholder files |
| [smart_class_sync1](https://github.com/epsilonnotpstu/smart_class_sync1) | Firebase Auth login/registration with role-based routing |
| [smart_class_sync2](https://github.com/epsilonnotpstu/smart_class_sync2) | Most complete version: courses, routine, class status, notes, feedback, notifications |

## Tech Stack

- **Flutter / Dart** (SDK `^3.8.1`)
- **Declared dependencies:**
  - `firebase_core`
  - `firebase_auth`
  - `cloud_firestore`
  - `firebase_storage`
  - `firebase_messaging`
  - `provider`
  - `flutter_spinkit`

## Project Structure

```text
lib/
├── main.dart                         # Default Flutter counter demo (not yet replaced)
├── models/user_model.dart            # empty placeholder
├── screens/
│   ├── splash_screen.dart            # empty placeholder
│   ├── login_screen.dart             # empty placeholder
│   ├── registration_screen.dart      # empty placeholder
│   ├── admin/admin_dashboard.dart    # empty placeholder
│   ├── student/student_dashboard.dart  # empty placeholder
│   └── teacher/teacher_dashboard.dart  # empty placeholder
└── services/auth_service.dart        # empty placeholder
```

## Getting Started

```bash
git clone https://github.com/epsilonnotpstu/smart_class_sync.git
cd smart_class_sync
flutter pub get
flutter run
```

Running the app shows the Flutter counter demo. No Firebase project setup is needed at this stage.

## Contributing

This repository is an early snapshot. The most complete version of the app is [smart_class_sync2](https://github.com/epsilonnotpstu/smart_class_sync2).

## License

Released under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto**, Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
