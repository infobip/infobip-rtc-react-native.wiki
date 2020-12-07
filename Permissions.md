Audio calls require `RECORD_AUDIO` permission and video calls require `CAMERA` permission.

You can get these permissions using following code:
```
if (Platform.OS === 'android') {
    const audioPermissionGranted = await PermissionsAndroid.request(PermissionsAndroid.PERMISSIONS.RECORD_AUDIO);
    if (audioPermissionGranted === PermissionsAndroid.RESULTS.GRANTED) {
      console.log('Granted permission for audio.');
    } else {
      console.warn('Denied permission for audio.');
    }

    const cameraPermissionGranted = await PermissionsAndroid.request(PermissionsAndroid.PERMISSIONS.CAMERA);
    if (cameraPermissionGranted === PermissionsAndroid.RESULTS.GRANTED) {
      console.log('Granted permission for video.');
    } else {
      console.warn('Denied permission for video.');
    }
}
```