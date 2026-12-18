<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
  <a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter#fr-flutter"><b>Read the docs</b></a> ·
  <a href="https://huggingface.co/FaceOnLive"><b>Try live demos</b></a> ·
  <a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter"><b>Get a trial</b></a> ·
  <a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter"><b>Talk to us</b></a>
</p>

# Face Attendance Project

## Flutter Sample App with Face Recognition SDK

![Cover Image](docs/github_cover.png)
![Cover Image](docs/Screenshots.png)

[Video Demo](https://user-images.githubusercontent.com/91896009/164498733-955df7c1-71d6-42e4-8cdc-7e6b7e30e460.mp4)

### Quick Links
[Website](https://www.faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter) | [Portfolio](https://portfolio.faceonlive.com) | [Hugging Face](https://www.huggingface.co/FaceOnLive) | [OpenKYC](https://github.com/FaceOnLive/OpenKYC) | [Contact](mailto:contact@faceonlive.com)

## Prerequisites
- Currently supports Android platform (arm64) only
- New AAR Library required for custom package names
- Flutter and Dart extensions recommended for your code editor
- Google Maps API key and Firebase account needed for full functionality

## Setup Instructions
1. Install [Flutter](https://docs.flutter.dev/get-started/install) and [Android Studio](https://developer.android.com/studio)
2. Clone the project
3. (Optional) Change package name: `flutter pub run change_app_package_name:main com.new.package.name` (Disclaimer: If you change the package name, you will need a new AAR Library)
4. Update app name in `android/app/src/main/AndroidManifest.xml`
5. Build APK: `flutter build apk --split-per-abi`
6. Create a Firebase project and set up Firestore
7. Run the project: `flutter run` or use your IDE's run button

## Demos
- You can check the [demo admin panel](https://face-attendance-dcec9.web.app/) here.
- Also for the demo of the app you can use the credentials in release page.

## Firebase Setup
For detailed instructions on setting up Firebase for this project, including authentication and Firestore configuration, please refer to our [Firebase Setup Guide](FIREBASE_SETUP.md).

## Common Errors and Solutions
- Red lines: Run `flutter pub get`
- SDK initialization error: Probably changed the package name

## Features
- [x] Easy attendance management with face verification
- [x] Multiple space support with separate attendance tracking
- [x] Admin and member logins
- [x] QR code for adding members and joining spaces
- [x] Dark mode
- [x] Use phone as a static verifier for automatic attendance
- [x] Weekend change option
- [ ] Face login (Coming soon)

## Data Structure
![Data Structure 1](docs/database_visualization/face_attendance_data_1.png)
![Data Structure 2](docs/database_visualization/face_attendance_data_2.png)
![Data Structure 3](docs/database_visualization/face_attendance_data_3.png)

## Contributing
We welcome contributions! Fork the repository and submit pull requests to help improve the project.

## Support
If you encounter any issues, please [contact us](http://faceonlive.com).

---

Built with [Flutter](https://docs.flutter.dev/get-started/install) and our [Super Fast Face SDK](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter) 🚀

If you find this project helpful, please star the repository and follow us for updates!

<!-- faceonlive-seo:start -->
## Face attendance system with Flutter: FAQ

**What is this face attendance app?**
A Flutter sample app with face recognition for attendance: mask-aware face verification, a Firebase backend and an admin panel. It is built on the Face Recognition SDK and currently supports Android (arm64).

**Can I build a face attendance system with it?**
Yes. Enrol employees, then identify them by face to record attendance. The README covers Flutter, Firebase and package-name setup.

**Do I need a different license for my own package name?**
Yes. If you change the package name you need a new AAR library from FaceOnLive; see the setup steps above. Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter).

**Looking for the full SDK?**
See the Face Recognition SDKs in the related repositories below, or the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter).

### Related repositories

| Need | Repository |
|---|---|
| Face recognition + liveness (Flutter) | [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) |
| ID card, passport & driver license OCR (with document liveness) (Flutter) | [ID-Card-Passport-Recognition-SDK-Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) |
| Face attendance system (open source) | [face-attendance-system](https://github.com/FaceOnLive/face-attendance-system) |
| Face access control (open source) | [face-access-control](https://github.com/FaceOnLive/face-access-control) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the Flutter docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter#fr-flutter) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Attendance-App-Flutter).

<!-- faceonlive-seo:end -->
