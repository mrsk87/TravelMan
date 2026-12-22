# TravelMan

Android app to keep a list of trips, written in Kotlin. Student project.

## Features

- Account creation and sign-in with Firebase Authentication
- Trip list with a form to add trips
- Trip deletion

Trips are kept in memory and are lost when the app closes. Editing is not implemented yet: the button only shows a message.

## Tech stack

Kotlin, Android SDK 34 (minimum 24), Firebase Authentication and Realtime Database, Gradle.

## Getting started

1. Open the project in Android Studio.
2. Create a Firebase project with email sign-in, a Realtime Database, and an Android app named `com.example.travelman`.
3. Replace `app/google-services.json` with the file from your Firebase project.
4. Run the app on an emulator or a phone.
