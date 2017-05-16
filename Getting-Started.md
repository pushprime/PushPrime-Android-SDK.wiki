## Installation

PushPrime can be easily added to your project via gradle. Add the following line in the dependencies section of your app's gradle file (usually build.gradle).

```gradle
compile 'com.pushprime:pushprime:0.1'
```

PushPrime Android SDK requires an API key, you can generate one easily by going to your [PushPrime dashboard](https://app.pushprime.com/websites).

![](https://pushprime-cdn.com/assets/wiki/ios_1.png)

After you have an api key, you need to specify it in your app's gradle file under defaultConfig section.

```gradle
defaultConfig {
        ...
        manifestPlaceholders = [pushprime_api_key: "Your PushPrime API Key"]
}
```

## Firebase Setup

PushPrime Android SDK requires a Google/Firebase API key to be present in the application. In order to setup your Firebase parameters, please follow the instructions below


1. Create a Firebase project in the [Firebase console](https://console.firebase.google.com/), if you don't already have one. If you already have an existing Google project associated with your mobile app, click Import Google Project. Otherwise, click Create New Project.
2. Click Add Firebase to your Android app and follow the setup steps. If you're importing an existing Google project, this may happen automatically and you can just download the config file.
3. When prompted, enter your app's package name. It's important to enter the package name your app is using; this can only be set when you add an app to your Firebase project.
4. At the end, you'll download a `google-services.json` file. You can download this file again at any time.
5. If you haven't done so already, copy this into your project's module folder, typically app/.
