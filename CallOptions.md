* [`static builder(): CallOptionsBuilder`](#builder)
* [`video(): boolean`](#video)
* [`customData(): any`](#customData)

<a name="builder"></a>
## `static builder(): CallOptionsBuilder`

### Description
Creates builder instance used to build new instance of `CallOptions`.

### Arguments
none

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let builder = CallOptions.builder();
let callOptions = builder.setVideo(true).build();
```

<a name="video"></a>
## `video(): boolean`

### Description
Getter for `video` field.

### Arguments
none

### Returns
[`boolean`] - value of `video` field indicating if call should include local video

### Example
```
let options = CallOptions.builder().setVideo(true).build();
let hasLocalVideo = options.video();
```

<a name="customData"></a>
## `customData()`

### Description
Getter for `customData` field.

### Arguments
none

### Returns
`any` - Value of `customData` field.

### Example
```
let callOptions = CallOptions.builder().setCustomData({city: "New York"}).build();
console.log('Call with customData options: ', callOptions.customData);
```