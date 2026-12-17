# Flutter & Dart Mobile Application Practicals

MCA Semester 3 cross-platform application development coursework. The primary application code is Dart; native platform scaffolding is retained for Flutter builds.

## Application index

| Project | Focus |
| --- | --- |
| [Student Portfolio Manager](Student-Portfolio-Manager/) | Login, registration, dashboard, student and course screens |
| [Travel Planner](travel_planner_p5/) | Home, exploration, bookings and profile screens |
| [Shared Login](shared_login_p6/) | Login practical |

## Local development

Install Flutter and Dart using the Flutter SDK; check each project's `pubspec.yaml` for its SDK constraints. Configure a supported emulator or device.

```bash
cd Student-Portfolio-Manager
flutter pub get
flutter analyze
flutter run
```

Use `flutter test` where the chosen project contains tests. Repeat from the relevant application directory. Preserve lockfiles and native platform configuration.

These applications are academic demonstrations; builds, device behavior and authentication have not been independently verified during this documentation update.
