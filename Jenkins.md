# Android
To make Android work, you need to install [SDK Tools](https://developer.android.com/sdk/index.html#Other)

and install elements with the following command lines:

    /opt/android-sdk-linux/tools/android update sdk --no-ui --all --filter android-22,sysimg-22,addon-google_apis-google-22

and

    /opt/android-sdk-linux/tools/android update sdk --no-ui --all --filter extra-android-m2repository,extra-android-support,extra-google-google_play_services,extra-google-m2repository,extra-google-webdriver

To make aapt work on 64bits unix system, you need to install 2 libs:

`sudo apt-get install lib32stdc++6 lib32z1`

#GitHub Plugin

To allow the github plugin to work, you need to configure the URL of your projet without the `.git`
Indeed, when using https, the plugin doesn't add the extension at the end of the URL.

![](https://i.imgur.com/evMMluv.png)