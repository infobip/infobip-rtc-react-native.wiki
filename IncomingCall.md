# `extends` [`Call`](./Call)

* [`accept(options?: CallOptions): void`](#acceptWithOptions)
* [`decline(): void`](#decline)
\
\
<a name="accept"></a>
## `accept(options?)`

### Description
Accepts the incoming call with custom call options as optional parameter, which ends up in both parties receiving `established` event, 
after accept is processed by Infobip WebRTC platform.

### Parameters
* `options`: [`CallOptions`](./CallOptions) - Call options to be used for accepting an incoming call. If not provided, default options will be used.

### Returns
`none`

### Example
```javascript
InfobipRTC.handleIncomingCall(payload)
    .then((incomingCall) => {
        console.log(`Received incoming call from ${incomingCall.source()}`);
        // accept with options
        let options = CallOptions.builder().setMute(true).build();
        incomingCall.accept(options);
        // accept with default options
        incomingCall.accept();
    })
    .catch((e) => {
        console.error('Error occurred while handling incoming call.', e);
    });
```


<a name="decline"></a>
## `decline()`

### Description
Declines the incoming call, which ends up in both parties receiving `hangup` event with proper status, after decline is processed by Infobip WebRTC platform.

### Parameters
`none`

### Returns
`none`

### Example
```javascript
InfobipRTC.handleIncomingCall(payload)
    .then((incomingCall) => {
        console.log(`Received incoming call from ${incomingCall.source()}`);
        incomingCall.decline();
    })
    .catch((e) => {
        console.error('Error occurred while handling incoming call.', e);
    });
}
```
