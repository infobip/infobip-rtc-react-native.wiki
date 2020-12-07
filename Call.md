* [`id(): string`](#id)
* [`on(eventName: string, eventHandler: any): void`](#on)
* [`hangup(): void`](#hangup)
* [`mute(boolean shouldMute): void`](#mute)

<a name="id"></a>
## `id(): string`

### Description
Returns ID of a call, unique identifier for every call on Infobip RTC platform.

### Arguments
none

### Returns
`string` - Call ID.

### Example
```
let token = await obtainToken();

let call = await InfobipRTC.call(token, 'Alice');
console.log('Call ID: ' + call.id());
```  
  
  
<a name="on"></a>
## `on(eventName, eventHandler)`

### Description
Configures event handler for call events.

### Arguments
* `eventName`: *string* - Name of call event. Allowed values are: `established`, `hangup`, `error`, `ringing`, `early-media`. `ringing` and `early-media` are for outgoing `Call` only.
`early-media` is used for phone number calls only. It is emitted when other side is sending ringback tone.
* `eventHandler`: *any* - Function that will be called when event occurs. Exactly one parameter is passed to function, when event occurs. For every event, there is set of fields that parameter will contain.  

** `established` - Contains hasLocalVideo and hasRemoteVideo fields.  
** `hangup` - Contains call status field, describing reason why call was hang up.  
** `error` - Contains call status field, describing reason why error occurrred.   
** `ringing` - Contains no fields.  
** `early-media` - Contains no fields.

### Returns
none

### Example
```
let token = await getToken();
let call = await InfobipRTC.call(token, 'Alice');
call.on('established', (event) => {
    console.log('Call established.');
});
```

<a name="hangup"></a>
## `hangup()`

### Description
Hangs up call, which ends up in both parties receiving hangup event, after hangup is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
let token = await getToken();
let call = await InfobipRTC.call(token, 'Alice');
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
`shouldMute`: *boolean* - Whether call should be muted after action or not.

### Returns
none

### Example
```
let token = await getToken();
let call = await InfobipRTC.call(token, 'Alice');
call.on('established', (event) => {
    console.log('Call established.');
    call.mute(true);
});
```
