# Capacitor & Android App

**See the [official documentation](https://capacitorjs.com/docs/getting-started)**

## Setup

**Prerequisite steps:**

- Clone the repo and go through the basic [setup](https://github.com/UBC-ART-and-Justice/digital-literacy/wiki) steps from the homepage to make sure that the website can run.
- [Install Android Studio](https://developer.android.com/studio/install) if you don't have it already. See also the [Capacitor notes](https://capacitorjs.com/docs/getting-started/environment-setup#android-requirements) on what SDK you need during installation



1. Build the site to get the current changes `npm run docs:build`. Optionally preview the built site with `npm run docs:preview`
2. While you can [open the project with a command](https://capacitorjs.com/docs/android#opening-the-android-project), you may run into errors doing so. Alternatively, run **Android Studio**, click `Open` and open the `android` directory of the project (NOT the main project root).
3. Wait for the project to finish building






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