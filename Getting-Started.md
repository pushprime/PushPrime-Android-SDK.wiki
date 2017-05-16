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

PushPrime Android SDK requires a Google/Firebase API key to be present in the application. In order to setup your Firebase parameters, please follow the instructions show at (https://firebase.google.com/docs/android/setup)[https://firebase.google.com/docs/android/setup]
