# Time Server App

Welcome to the PNTP Time server app. This page will help you getting started with your app and explain the functionality behind the app.

## Getting started

You will need an android smart phone, preferably one that's rooted, but that isn't necessary for basic functionality. Download this project and extract it to a directory of your choice. For our instructions we will be using `~/Documents/PNTP/`.

### Prerequisites

On top of the smart phone you will need the following programs:

[Node Package Manager](https://www.npmjs.com/get-npm)
[Android Studio](https://developer.android.com/studio/)
[Java JDK or JRE](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
[Gradle](https://gradle.org/install/)

For Macs
[Android File Transfer](https://www.android.com/filetransfer/)

## Building

Once you have all items installed on your system you will open Android Studio and select `open an existing Android Studio Project`. Navigate to the directory you extracted the PNTP project to and select it. Once it's open go to the top bar, select Android Studio, preferences. Search for SKD, then select the SDK's you'll need for your phone. This app supports Nougat to Pie SDKs (24 - 28). After that is selected hit apply and okay. At the bottom of your project there should be a terminal, click in the terminal area and past `./gradlew build`. This will build the APK and drop it in the `app/build/outputs/apk/` directory in either the `debug` or `release` directory.

## Installing

To install the APK on your phone you'll need to have developer settings enabled and USB debugging turned on. Usually this is Done by going into your settings, about phone, and tapping on the OS version several times (usually around 5). You will get an alert saying that you are now a developer. Go back into your settings, go to advanced or more settings, Developer Options and select USB Debugging as well as Install via USB. Now that's complete plug your phone into your computer and on your phone select *File Transfer*. On your computer open either a new explorer window or on mac open Android File Transfer. Navigate to a directory you want the APK to be, the downloads directory is usually a good one. Drag the APK from `app/build/outputs/apk/release` to the directory of your choice. Unplug the phone and use a file explorer on the phone to navigate to the APK, click it and install it.
