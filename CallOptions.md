* [`static builder(): CallOptionsBuilder`](#builder)
* [`video(): boolean`](#video)
* [`customData(): any`](#customData)
\
\
<a name="builder"></a>
## `static builder()`

### Description
Creates a builder instance used to build a new instance of `CallOptions`.

### Arguments
`none`

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example
```javascript
let builder = CallOptions.builder();
let callOptions = builder.setVideo(true).build();
```


<a name="video"></a>
## `video()`

### Description
Getter for the `video` field.

### Arguments
`none`

### Returns
`boolean` - Value of the `video` field indicating whether the call should include local video.

### Example
```javascript
let options = CallOptions.builder().setVideo(true).build();
let hasLocalVideo = options.video();
```


<a name="customData"></a>
## `customData()`

### Description
Getter for the `customData` field.

### Arguments
`none`

### Returns
`any` - Value of the `customData` field containing custom additional information.

### Example
```javascript
let callOptions = CallOptions.builder().setCustomData({city: "New York"}).build();
console.log(`Call with customData options: ${callOptions.customData()}`);
```
