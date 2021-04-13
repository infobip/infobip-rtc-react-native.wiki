#### Android
Audio calls require `RECORD_AUDIO` permission and video calls require `CAMERA` permission.

You can get these permissions using the following code:


```javascript
PermissionsAndroid.request(PermissionsAndroid.PERMISSIONS.RECORD_AUDIO).then((permissionStatus) => {
    if (permissionStatus === PermissionsAndroid.RESULTS.GRANTED) {
        console.log('Granted permission for audio.');
    } else {
        console.warn('Denied permission for audio.');
    }
});

PermissionsAndroid.request(PermissionsAndroid.PERMISSIONS.CAMERA).then((permissionStatus) => {
    if (permissionStatus === PermissionsAndroid.RESULTS.GRANTED) {
        console.log('Granted permission for video.');
    } else {
        console.warn('Denied permission for video.');
    }
});
```


#### iOS
Recording audio or video always requires explicit permission from the user.
iOS requires that your app provide static messages to display to the user when the system asks for camera or microphone permission:
   * If your app uses device cameras, include the `NSCameraUsageDescription` key in your app’s Info.plist file.
   * If your app uses device microphones, include the `NSMicrophoneUsageDescription` key in your app’s Info.plist file.

For each key, provide a message that explains to the user why your app needs to capture media, so that the user can feel confident granting permission to your app.
Please check the [official documentation](https://developer.apple.com/documentation/avfoundation/avcapturedevice/1624584-requestaccess?language=swift) for additional details. 
