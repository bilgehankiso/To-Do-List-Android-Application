# To-Do List Android Application

## Project Overview

An Android sample application with account registration/login and a per-user list of activity items stored in
Firebase Realtime Database.

## Features and Flow

- Registration is the launcher activity; users can proceed to login.
- `MainActivity` loads and updates the current user's `activities` data.
- The UI provides the list/add/update flow implemented by the activity and its layouts.

## Technology Stack

- Java and Android; compile/target SDK 31, minimum SDK 21.
- Android Gradle Plugin 7.0.3 and Gradle Wrapper 7.0.2.
- Firebase Authentication 21.0.1 and Firebase Realtime Database 20.0.2.

## Repository Structure

- `app/src/main/java/com/example/myapplication/`: registration, login, main activity, and user model.
- `app/src/main/res/`: layouts and application resources.
- `app/src/test/` and `app/src/androidTest/`: generated sample test classes.
- `app/build.gradle`, `gradlew`, and `settings.gradle`: Android build configuration.

## Setup and Run

Open the project in Android Studio with SDK API 31. Configure Firebase and place the generated
`google-services.json` in `app/` (not included in this repository), then run:

```sh
./gradlew assembleDebug
./gradlew test
```

## Architecture and Integrations

Firebase Authentication identifies the current account. `MainActivity` reads/writes its activity-list node in
Firebase Realtime Database. The launcher activity is `Register`.

## Roadmap and Known Limitations

- The included tests are Android template tests and do not verify task persistence or account flows.
- Firebase configuration and database rules are external prerequisites.
- No TODO/FIXME markers were found in the application source.

## Verification Required

The database schema and access rules are not defined in the repository; confirm them in the Firebase project
before deployment.
