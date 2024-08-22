# Capacitor & Android App

**See the [official documentation](https://capacitorjs.com/docs/getting-started)**

## Setup

**Prerequisite steps:**

- Clone the repo and go through the basic [setup](https://github.com/UBC-ART-and-Justice/digital-literacy/wiki) steps from the homepage to make sure that the website can run.
- [Install Android Studio](https://developer.android.com/studio/install) if you don't have it already. See also the [Capacitor notes](https://capacitorjs.com/docs/getting-started/environment-setup#android-requirements) on what SDK you need during installation



1. Build the site to get the current changes `npm run docs:build`. Optionally preview the built site with `npm run docs:preview`
2. Run `npx cap sync` to sync our web application to the native project
2. While you can [open the project with a command](https://capacitorjs.com/docs/android#opening-the-android-project), you may run into errors doing so. Instead, open **Android Studio**, click `Open` to open our project, and select the `android` directory of our repository (NOT the root directory). Wait for the project to finish setup. You can see the progress in the bottom bar.
3. Press the 4 bar menu, and go to `File` > `Sync project with Gradle files`. This should resolve any errors.

The app is now ready for you to run on the tablet or on an emulator.

### Run app on the tablet

1. See the [Guide on how to 'Run apps on a hardware device '](https://developer.android.com/studio/run/device). We recommend using a wired conenction with the actual tablet device.
2. Once you see the tablet listed in the top bar (ex. `LENOVO Lenovo TB-8506F`), you can click the play button to run the app. It will take some time to build and install the app.







## Initial Installation

> [!CAUTION]
> You likely won't need to do this. This section is for reference in case we need to rebuild the project from scratch.

```
npm i @capacitor/core
npm i -D @capacitor/cli
```

```
npx cap init
```

```
npm install @capacitor/android
```

```
npx cap add android
```

Open Android Studio and import the android/ directory as an Android Studio project.