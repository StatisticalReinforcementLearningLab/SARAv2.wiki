## Android
- **Debug build** Step to directly compile and run a debug build for android
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova run android --source-map`

- **Production build** Steps to compile and run a production build for android
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova build android --prod --release --source-map`<br><br>
> `rm sarav3.apk`<br><br>
> `~/Library/Android/sdk/build-tools/29.0.2/zipalign -v 4  ./platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk sarav3.apk`<br><br>
> `rm sara-release.apk`<br><br>
> `~/Library/Android/sdk/build-tools/29.0.2/apksigner sign --ks my-release-key.keystore --out ./sara-release.apk ./sarav3.apk`<br><br>

<br><br>


## iOS