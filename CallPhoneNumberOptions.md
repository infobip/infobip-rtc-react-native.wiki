* [`from: string`](#from)
* [`recordingOptions: RecordingOptions`](#recordingOptions)
\
\
<a name="from"></a>
## `from`

### Description
Getter for the `from` field.

### Returns
`string` - Value of the `from` field indicating what phone number should be used when making the call.

### Example
```javascript
let options = new CallPhoneNumberOptions('33712345678');
console.log(`Call from number ${options.from}`);
```

<a name="recordingOptions"></a>
## `recordingOptions`

### Description
Getter for the `recordingOptions` field.

### Returns
`RecordingOptions` - Value of the `RecordingOptions` field indicating what recording configuration should be used for the call.

### Example
```javascript
let recordingOptions = new RecordingOptions(true, false);
let callPhoneNumberOptions = new CallPhoneNumberOptions('33712345678', recordingOptions);
console.log(`Call audio stream will be recorded ${callPhoneNumberOptions.recordingOptions.audio}`);
```
