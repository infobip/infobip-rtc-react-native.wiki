* [`id(): string`](#id)
* [`correlationId(): string`](#correlationId)
* [`source(): User`](#source)
* [`destination(): User`](#destination)
* [`hasLocalVideo(): string`](#hasLocalVideo)
* [`hasRemoteVideo(): string`](#hasRemoteVideo)
* [`on(event: string, callback: Function): void`](#on)
* [`hangup(): void`](#hangup)
* [`mute(shouldMute: boolean): void`](#mute)
* [`speakerphone(enabled: boolean): void`](#speakerphone)
* [`muted(): boolean`](#muted)
* [`speakerphoneOn(): boolean`](#speakerphoneOn)
* [`localVideo(localVideo: boolean): void`](#localVideo)
\
\
<a name="id"></a>
## `id()`

### Description
Returns a unique call identifier on Infobip RTC platform.

### Arguments
`none`

### Returns
`string` - Call ID.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
console.log(`Call ID: ${call.id()}`);
``` 


<a name="correlationId"></a>
## `correlationId()`

### Description
Returns a unique conversation identifier shared for every call leg included in a single conversation.

### Arguments
`none`

### Returns
`string` - Correlation ID.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
console.log(`Correlation ID: ${call.correlationId()}`);
``` 


<a name="source"></a>
## `source()`

### Description
Returns the user who initiated the call.

### Arguments
`none`

### Returns
[`User`](./User) - User who initiated the call.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
let source = call.source();
```


<a name="destination"></a>
## `destination()`

### Description
Returns the user who is receiving the call.

### Arguments
`none`

### Returns
[`User`](./User) - User who received the call.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
let destination = call.destination();
```


<a name="hasLocalVideo"></a>
## `hasLocalVideo()`

### Description
Returns information whether the current call has local video.

### Arguments
`none`

### Returns
`boolean` - `true` if the call has local video, otherwise `false`.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
let callType = call.hasLocalVideo() ? 'video' : 'audio';
console.log(`Making ${callType} call.`);
```


<a name="hasRemoteVideo"></a>
## `hasRemoteVideo()`

### Description
Returns information whether the current call has remote video.

### Arguments
`none`

### Returns
`boolean` - `true` if the call has remote video, otherwise `false`.

### Example
```javascript
let incomingCall = await InfobipRTC.handleIncomingCall(payload);
if (incomingCall) {
    let callType = incomingCall.hasRemoteVideo() ? 'video' : 'audio';
    console.log(`Received ${callType} call.`);
}
```


<a name="on"></a>
## `on(event, callback)`

### Description
Configures the event handler for call events.

### Arguments
* `event`: `string` - Name of the call event. 
Allowed values are: `ringing`, `early-media`, `established`, `updated`, `hangup` and `error`. 
`ringing` and `early-media` events are for outgoing `Call` only.
`early-media` event is used for phone number calls only. It is emitted when other side is sending ringback tone.
* `callback`: `Function` - Function that will be called when specified event occurs, with exactly one parameter being passed to the function containing event information. 
Depending on the event, the passed parameter will contain a set of fields that will describe the event, namely:

    * `ringing` - No additional fields will be passed.
        + ```event = {}```
    * `early-media` - No additional fields will be passed.
        + ```event = {}```
    * `established` - `hasLocalVideo` and `hasRemoteVideo` fields will be provided.
        + ``` event =  { hasLocalVideo: false, hasRemoteVideo: false } ```
    * `updated` - `hasLocalVideo` and `hasRemoteVideo` fields will be provided.
        + ``` event =  { hasLocalVideo: true, hasRemoteVideo: false } ```
    * `hangup` - Call status field (instance of [`ErrorCode`](.ErrorCode) class), describing the reason why the call was hung up will be provided.
        + ``` event =  { id: 0, description: 'No error.', name: 'NO_ERROR' } ```
    * `error` - Contains call status field (instance of [`ErrorCode`](.ErrorCode) class), describing the reason why the error occurred will be provided.
        + ``` event =  { id: 5002, description: 'The end user is currently busy and can not receive a call.', name: 'EC_VOICE_USER_BUSY' } ```

### Example
Let's assume that you're using `InfobipRTCVideoView` React Component with ids `local` and `remote`. 
When you receive the `established` event from our SDK, the following things happen:

- The local video track is attached to the view component with the id `local`
- The remote video track is attached to the view component with id `remote`

Because of this, when receiving the `established` event, all you actually need to do is check whether the call has any
local or remote video and handle the view visibility accordingly.

In case some changes occurred during the call (e.g. a participant toggles video), the `InfobipRTCVideoView` is being updated so you
always have up-to-date information whether video is being delivered.

For instance, let's consider a participant toggles video or screen share, then:

- In case it's an audio call, when a local participant starts sending video or initiates screen share, they should display the 
corresponding `InfobipRTCVideoView` with the id `local`, while the remote participant should start displaying the `InfobipRTCVideoView` with the id `remote`.
- In a video call where both participants already have video, when one participant starts sharing their screen, we update the video tracks in `InfobipRTCVideoView`
internally in the SDK so both participants don't have to perform any actions, as they are already displaying corresponding views.

```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');

call.on('ringing', () => _ => {
    console.log('Ringing....');
});
call.on('early-media', () => _ => {
    console.log('Ringing....');
});
call.on('established', (event) => {
    $('#local').hidden = !event.hasLocalVideo;
    $('#remote').hidden = !event.hasRemoteVideo;
});
call.on('updated', (event) => {
    $('#local').hidden = !event.hasLocalVideo;
    $('#remote').hidden = !event.hasRemoteVideo;
});
call.on('hangup', function(event) {
    console.log(`Call finished. Status: ${event.name}`);
});
call.on('error', function(event) {
    console.log(`Call finished. Error: ${event.name}`);
});
```


<a name="hangup"></a>
## `hangup()`

### Description
Hangs up a call, which ends up in both parties receiving a `hangup` event, after the hangup is processed by Infobip WebRTC platform.

### Arguments
`none`

### Returns
`none`

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
call.on('established', (event) => {
    console.log('Call established.');
    call.hangup();
});
```


<a name="mute"></a>
## `mute(shouldMute)`

### Description
Toggles mute option.

### Arguments
`shouldMute`: `boolean` - Whether the call should be muted after the action.

### Returns
`none`

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
call.on('established', (event) => {
    console.log('Call established.');
    call.mute(true);
});
```


<a name="speakerphone"></a>
## `speakerphone(enabled)`

### Description
Controls whether audio should be played on the speakerphone. When a call is started, it is disabled by default.

### Arguments
`enabled`: `boolean` - Whether audio should be played on the speakerphone.

### Returns
`none`

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
call.on('established', (event) => {
    console.log('Call established.');
    call.speakerphone(true);
});
```


<a name="muted"></a>
## `muted()`

### Description
Returns information whether audio is muted.

### Arguments
`none`

### Returns
`boolean` - `true` if audio is muted, otherwise `false`.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
call.on('established', (event) => {
    call.mute(true);
    let muted = call.muted() ? "muted" : "not muted";
    console.log(`Audio is ${muted}`);
});
```


<a name="speakerphoneOn"></a>
## `speakerphoneOn()`

### Description
Returns information whether speakerphone is enabled.

### Arguments
`none`

### Returns
`boolean` - `true` if speakerphone is enabled, otherwise `false`.

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
call.on('established', (event) => {
    call.mute(true);
    let speakerphone = call.speakerphoneOn() ? "on" : "off";
    console.log(`Speakerphone is ${speakerphone}`);
});
```


<a name="localVideo"></a>
## `localVideo(localVideo)`

### Description
Controls whether local video should be enabled. For video calls it is enabled by default.

### Arguments
`localVideo`: `boolean` - Whether local video should be enabled.

### Returns
`none`

### Example
```javascript
let token = await getToken();

let call = await InfobipRTC.call(token, 'alice');
call.on('established', (event) => {
    call.localVideo(true);
});
```
