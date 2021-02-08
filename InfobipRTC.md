* [`call(token, destination, options): Promise<Call>`](#call)
* [`callPhoneNumber(token, destination): Promise<Call>`](#callPhoneNumber)
* [`callConversations(token, options): Promise<Call>`](#callConversations)
* [`callSIP(token, destination, options): Promise<Call>`](#callSIP)
* [`callDynamicDestination(token, options): Promise<Call>`](#callDynamicDestination)
* [`registerForActiveConnection(token, incomingCallEventListener)`](#registerForActiveConnection)
\\
\\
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
  let token = await getToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  let options = CallOptions.builder().setVideo(true).build();
  let outgoingCall = await InfobipRTC.call(token, 'alice', options);

  outgoingCall.on('ringing', () => console.log('Call is ringing.'));
  outgoingCall.on('established', (event) => console.log('Call is established.'));
  outgoingCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  outgoingCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```
\\
\\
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
  let token = await getToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  
  let phoneCall = await InfobipRTC.callPhoneNumber(token, '41793026727');

  phoneCall.on('ringing', () => console.log('Call is ringing.'));
  phoneCall.on('established', (event) => console.log('Call is established.'));
  phoneCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  phoneCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```
\\
\\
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
  let token = await getToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  let options = CallOptions.builder().setVideo(true).build();
  let outgoingCall = await InfobipRTC.callConversations(token, options);

  outgoingCall.on('ringing', () => console.log('Call is ringing.'));
  outgoingCall.on('established', (event) => console.log('Call is established.'));
  outgoingCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  outgoingCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```           
\\
\\
<a name="callSIP"></a>
## `static callSIP(token, destination, options): Promise<Call>`

### Description
Makes an outgoing call to a SIP server. Pre-requisite is setting up your SIP host on our platform (contact your account manager for this). After setup is completed, you can use this method.

### Arguments
* `token`: *string* - Authentication token.
* `destination`: *string* - Destination to call (will be in Request-URI of SIP call).
* `options`: [*CallOptions*](./CallOptions) - Additional options for making a call.

### Returns
[`Promise<Call>`](./Call) - Promise that resolves to created call.

### Example
```
try {
  let token = await getToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  let options = CallOptions.builder().setVideo(true).build();
  let outgoingCall = await InfobipRTC.callSIP(token, 'alice', options);

  outgoingCall.on('ringing', () => console.log('Call is ringing.'));
  outgoingCall.on('established', (event) => console.log('Call is established.'));
  outgoingCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  outgoingCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```
\\
\\
<a name="callDynamicDestination"></a>
## `static callDynamicDestination(token, options): Promise<Call>`

### Description
Makes an outgoing call to destination specified by client-defined API. Pre-requisite is setting up your API URL on our platform (contact your account manager for this). After setup is completed, you can use this method. Before actual call is made, we will call your API to resolve destination (and source number to be sent to destination). Also, you can control whether call will be placed to another WebRTC user or to actual phone number.  
  
Request that is being sent to your API will have JSON body with three fields, `source` - original identity of user that is making call, `hasVideo` - whether call contains video and `customData` - JSON serialized object that is set in optional parameter in this function. Also, `Authorization` header will be sent, if Basic auth is configured with your account manager.  
Request example:  
```
POST example.com/webrtc HTTP/1.1
Authorization:  Basic QWxpY2U6QWxpY2U=

{
  "source": "Alice",
  "customData": {
    "myUserId": "MyAlice"
  }
}
```
  
In response, we expect `Content-Type` header to be present with `application/json` value, and JSON body with `action`, `source` and `destination` fields present as `string`s.  
`action` should contain one of two values; `call` meaning we should place call to another WebRTC user, `call_phone_number` meaning we should place call to actual phone number.  
`source` should contain value that we will display as caller when placing a call.
`destination` should contain actual destination where you want call to be placed.  
Response example:  
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8

{
  "action": "call_phone_number",
  "source": "33712345678",
  "destination": "41793026727"
}
```

### Arguments
* `token`: *string* - Authentication token.
* `options`: [*CallOptions*](./CallOptions) - Additional options for making a call.

### Returns
[`Promise<Call>`](./Call) - Promise that resolves to created call.

### Example
```
try {
  let token = await getToken();
  if (!token) {
    return showError('Error occurred while obtaining access token!');
  }
  let options = CallOptions.builder().setVideo(true).build();
  let outgoingCall = await InfobipRTC.callDynamicDestination(token, options);

  outgoingCall.on('ringing', () => console.log('Call is ringing.'));
  outgoingCall.on('established', (event) => console.log('Call is established.'));
  outgoingCall.on('hangup', (event) => console.log('Call finished with status ' + event.name));
  outgoingCall.on('error', (event) => console.log('Something went wrong: ' + event.name));
} catch (e) {
  console.log(e);
}
```           
\\
\\
<a name="registerForActiveConnection"></a>
## `static registerForActiveConnection(token, incomingCallEventListener)`

### Description
Starts listening for incoming calls using active WebSocket connection to Infobip WebRTC platform. Authentication is done via token passed as first parameter. Behaviour on incoming call is defined by the second parameter.

### Arguments
* `token`: [*String*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Generated by client's app via Infobip's [HTTP /webrtc/1/token](https://dev.infobip.com/webrtc/generate-token) method.
* `incomingCallEventListener`: callback method that will be executed once incoming call event is received.

### Returns
none

### Example
```
let token = getToken();
InfobipRTC.registerForActiveConnection(token, (incomingCall) => {
    console.log('Received incoming call from: %s', incomingCall.source());
    incomingCall.on('established', (e) => console.log('Call established.'));
    incomingCall.accept();
});
```
