## Android
- **Debug build** Step to directly compile and run a debug build for android
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova run android --source-map`

- **Production build** Steps to directly compile and run a production build for android
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova build android --prod --release --source-map`
> `rm sarav3.apk`
> `~/Library/Android/sdk/build-tools/29.0.2/zipalign -v 4  ./platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk sarav3.apk`
> `rm sara-release.apk`
> `~/Library/Android/sdk/build-tools/29.0.2/apksigner sign --ks my-release-key.keystore --out ./sara-release.apk ./sarav3.apk`
<br><br>


## iOS