* [`call(token, destination, options): Promise<Call>`](#call)
* [`callPhoneNumber(token, destination): Promise<Call>`](#callPhoneNumber)
* [`callConversations(token, options): Promise<Call>`](#callConversations)


<a name="call"></a>
## `static call(token, destination, options): Promise<Call>`

### Description
Makes an outgoing call to another user of Infobip's WebRTC platform.

### Arguments
* `token`: *string* - Authentication token.
* `destination`: *string* - Destination identity to call.
* `options`: [*CallOptions*](./CallOptions) - Additional options for making a call.

### Returns
[`Promise<Call>`](./Call) - Promise that resolves to created call.

### Example
```
try {
  let token = await obtainToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  let options = CallOptions.builder().setVideo(true).build();
  let outboundCall = await InfobipRTC.call(token, destination, options);

  outgoingCall.on('ringing', () => console.log('Call is ringing.'));
  outgoingCall.on('established', (event) => console.log('Call is established.'));
  outgoingCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  outgoingCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```


<a name="callPhoneNumber"></a>
## `static callPhoneNumber(token, destination): Promise<Call>`

### Description
Makes an outgoing call to given phone number (actual phone device, connected to Public Switched Telephone Network, mobile or landline).

### Arguments
* `token`: *string* - Authentication token.
* `destination`: *string* - Destination identity to call.

### Returns
[`Promise<Call>`](./Call) - Promise that resolves to created call.

### Example
```
try {
  let token = await obtainToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  
  let phoneCall = await InfobipRTC.callPhoneNumber(token, destination);

  phoneCall.on('ringing', () => console.log('Call is ringing.'));
  phoneCall.on('established', (event) => console.log('Call is established.'));
  phoneCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  phoneCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```

<a name="callConversations"></a>
## `static callConversations(token, options): Promise<Call>`

### Description
Makes an outgoing call to Infobip Conversations platform. 

### Arguments
* `token`: *string* - Authentication token.
* `options`: [*CallOptions*](./CallOptions) - Additional options for making a call.

### Returns
[`Promise<Call>`](./Call) - Promise that resolves to created call.

### Example
```
try {
  let token = await obtainToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  let options = CallOptions.builder().setVideo(true).build();
  let outboundCall = await InfobipRTC.callConversations(token, options);

  outgoingCall.on('ringing', () => console.log('Call is ringing.'));
  outgoingCall.on('established', (event) => console.log('Call is established.'));
  outgoingCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  outgoingCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```