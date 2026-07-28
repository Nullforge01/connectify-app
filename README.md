# Connectfy

**Where conversations connect.**

Connectfy is a username-based messaging app — no phone number required. Built with:

- **Android (Java + XML layouts)**
- **Firebase** (Authentication, Firestore, Cloud Messaging)

## Features (v1)

- Username + password signup/login
- Search/add users by username
- Real-time 1:1 chat
- Online/offline status
- Message delivery states (sent → delivered → seen)
- Edit sent messages (shows an "Edited" tag)
- Seen receipts (timestamped, not just a checkmark)
- Message reactions
- Pinned & muted conversations
- Light + dark mode

Reels/Updates, group chats, and calls are planned for a later version — the UI already reserves space for them.

## Setup

1. Create a Firebase project at https://console.firebase.google.com
2. Add an Android app with package name `com.connectfy.app`
3. Download the real `google-services.json` and replace the placeholder at the project root
4. Enable **Authentication → Email/Password** and **Firestore Database** in the Firebase console
5. Open the `Connectfy` folder in Android Studio and let Gradle sync

## Building the APK via GitHub Actions

Every push to `main` automatically builds a debug APK. Check the **Actions** tab, open the latest run, and download the `connectfy-debug-apk` artifact.
