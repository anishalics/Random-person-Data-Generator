# Random Person Data Generator (Android)

An Android app in Java that shows a made-up person each time it opens: a picture, name, username, gender, address, email, phone number and, for some countries, an ID number.

The data comes from the free [Random User](https://randomuser.me/) API, so none of the people are real.

- Loads and reads the JSON data with [Volley](https://github.com/google/volley)
- Downloads the picture on a background thread

An early practice project from 2022.

## Run it

Open the project in Android Studio and run it on a phone or emulator with Android 5.0 or newer and an internet connection. This is an older project, so if Android Studio says it doesn't work with your Java version, choose JDK 11 as the Gradle JDK in **Settings > Build, Execution, Deployment > Build Tools > Gradle**.
