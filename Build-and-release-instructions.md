## Android
- **Debug build** Step to directly compile and run a debug build for android
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova run android --source-map`

- **Production build** Steps to compile and run a production build for android
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova build android --prod --release --source-map`<br><br>
> `rm sarav3.apk`<br><br>
> `~/Library/Android/sdk/build-tools/29.0.2/zipalign -v 4  ./platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk sarav3.apk`<br><br>
> `rm sara-release.apk`<br><br>
> `~/Library/Android/sdk/build-tools/29.0.2/apksigner sign --ks my-release-key.keystore --out ./sara-release.apk ./sarav3.apk`<br><br>
- Add the extra codes in `OneSignalPush` and `NotificationExtenderOneSignal ` if you haven't done so. [Link](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/copy_these_files) 
- Upload app to the app store.
<br><br>


## iOS
- First, make sure you followed all the steps to add the notification extension from the OneSignal website. You need to follow the extra step `iOS Service Extensions` from [here](https://documentation.onesignal.com/docs/cordova-sdk-setup)
- Add the extra codes in `OneSignalPush` and `NotificationExtenderOneSignal ` if you haven't done so. [Link](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/copy_these_files) 
- Make sure you update the server address.
- Select `OneSignalNotificationServiceExtension` > Info. Right click to add a row. Add `App Transport Security Settings` and under it add `Allow Arbitrary Loads` and set it to `YES` from `NO.` 
- Issue the following command and prepare 
> `SENTRY_SKIP_AUTO_RELEASE=true ionic cordova build android --prod --release --source-map`<br><br>
- Issue the following commands to remove unwanted platforms from Sentry
> cd platforms/ios/SARA/Plugins/sentry-cordova/Sentry.framework<br>
> lipo -info Sentry<br>
> lipo -remove i386 Sentry -o Sentry<br>
> lipo -remove x86_64 Sentry -o Sentry<br>
> lipo -info Sentry<br>
- Archieve and try to upload as usual.
