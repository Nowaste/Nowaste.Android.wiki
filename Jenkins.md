Pour faire fonctionner Android, il faut installer le [SDK Tools](https://developer.android.com/sdk/index.html#Other)

et installer les éléments avec les commandes suivantes:

    `/opt/android-sdk-linux/tools/android update sdk --no-ui --all --filter android-22,sysimg-22,addon-google_apis-google-22`

    `/opt/android-sdk-linux/tools/android update sdk --no-ui --all --filter extra-android-m2repository,extra-android-support,extra-google-google_play_services,extra-google-m2repository,extra-google-webdriver`

Pour faire fonctionner le tool aapt sur une machine linux 64bits, il est nécessaire d'installer 2 libs supplémentaires:
`sudo apt-get install lib32stdc++6 lib32z1`