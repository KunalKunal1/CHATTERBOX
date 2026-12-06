# Chatterbox Android Prototype

A native Android messaging UI prototype built with Kotlin and Jetpack Compose.

## What works in this prototype
- Sample conversation list
- Open a conversation
- Send messages locally in the current app session
- Search conversations
- New-chat button shows a simple demo dialog
- Material 3 styling and basic navigation

## What is not implemented yet
This is a UI prototype, not a production messaging service. Messages are stored in memory and disappear when the app process is restarted. It does not yet include real accounts, Firebase, push notifications, media upload, group chat, or end-to-end encryption.

## Open in Android Studio
1. Extract the ZIP.
2. Open the `ChatterboxAndroidPrototype` folder in Android Studio.
3. Let Gradle sync.
4. Run on an Android emulator or connected Android phone.

Requirements:
- Android Studio with a compatible Android SDK
- JDK 17
- Internet access for the first Gradle dependency download

The project uses the standard Android Gradle Plugin and Compose dependencies. If Android Studio offers to upgrade Gradle or the Android Gradle Plugin, prefer its compatible suggested version.

## Suggested next steps
1. Add Firebase Authentication.
2. Create Firestore `users`, `chats`, and `messages` collections.
3. Add and test strict Firestore Security Rules before using real user data.
4. Add Firebase Cloud Messaging through a trusted backend.
5. Add reporting, blocking, account deletion, privacy policy, and abuse controls before a public release.

Do not use real sensitive conversations in this demo.
