# Mini WhatsApp — Android College Project

An Android messaging-app **prototype** created as a college learning project. The submitted source uses Java, XML layouts, AndroidX, and Firebase services.

> **Honest project status:** this is not a complete WhatsApp clone. The Chats, Friends, and Requests tabs are UI placeholders; message delivery, contact discovery, friend requests, and profile editing are not implemented. Firebase sign-in/database behavior still requires configuration and real-device testing.

## Technology stack found in the submitted source

- Java
- Android Studio / Android SDK
- XML layouts
- Firebase Phone Authentication
- Firebase Realtime Database
- AndroidX, Material Components, ViewPager, CircleImageView

## What was cleaned up in this repository

- Removed generated IDE/build/cache files from the repository package.
- Added a Git ignore file for local build output, Firebase configuration, and signing keys.
- Restored an authentication-state check before showing the main screen.
- Corrected sign-out navigation so the user returns to the welcome screen.
- Reworked phone verification validation and callbacks to avoid requesting verification with an empty number or using a missing verification ID.
- Removed the incomplete progress-dialog flow that could cause a null-reference crash.
- Standardized the Realtime Database user node to `Users/{uid}` and made profile text fields handle missing values safely.
- Removed a duplicate Firebase Authentication dependency declaration.

These are source-level corrections; they are **not a claim that the app has been successfully built or tested against a live Firebase project**.

## Screens and current behavior

- `StartActivity`: welcome screen and entry point to phone verification.
- `PhoneEntry`: phone-number verification flow (the original project was configured for Egyptian `+20` numbers).
- `MainActivity`: toolbar and three-tab layout.
- `SettingsActivity`: reads basic profile text fields from Realtime Database.
- `ChatsFragment`, `FreindsFragment`, `RequistsFregment`: currently placeholder tabs.

## Setup

1. Open the project root in Android Studio.
2. Create a Firebase project and register an Android app with application ID `com.example.whatsapp`.
3. Download the Firebase `google-services.json` file and place it in `app/` locally. This file is intentionally excluded from Git.
4. Enable **Phone** as a sign-in provider in Firebase Authentication.
5. Create/enable Firebase Realtime Database and configure restrictive rules for your test users. Do not use public read/write rules.
6. Sync Gradle, then run on a physical Android device or emulator. Phone authentication may require SHA fingerprints, billing/quotas, test phone numbers, and Firebase console configuration.

The original uploaded archive did not contain `google-services.json`, so Firebase functionality cannot be verified from the supplied files alone.

## Important limitations / next development tasks

1. Implement user discovery and populate the Friends tab.
2. Implement friend requests and their accept/reject flow.
3. Implement chat list and real-time one-to-one messaging.
4. Add profile name/status editing and image upload (for example, Firebase Storage, with appropriate configuration).
5. Add loading/error/empty states, tests, and screenshots from a verified running build.
6. Review and update the legacy Android Gradle/Firebase toolchain before production use.

## Suggested CV entry

**Mini WhatsApp — Android Messaging App Prototype** | Java, XML, Firebase Authentication, Firebase Realtime Database

Built a college Android application prototype with a tab-based interface, phone-number authentication flow, and Firebase-backed user profile data. Organized the app into Activities and Fragments and implemented authentication-state navigation.

Only include this entry if you are comfortable explaining that it is a college prototype and that chat/friend-request functionality remains unfinished. Do not describe it as a completed real-time messaging application.
