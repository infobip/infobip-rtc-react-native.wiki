* [`setVideo(video: boolean)`](#setVideo)
* [`setCustomData(customData: any)`](#setCustomData)
* [`build()`](#build)

<a name="setVideo"></a>
## `setVideo(video)`

### Description
Setter for `video` field. 

### Arguments
`video`: *boolean* - true if we should enable video for this call. If not set by this method, we consider that video is not enabled.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setVideo(true);
```

<a name="setCustomData"></a>
## `setCustomData(customData)`

### Description
Setter for `customdata` field. 

### Arguments
`customData`: *any* - object containing custom data. If not set by this method, we consider that there are no custom data. This object will be forwarded to the other peer in incoming call event.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setCustomData({city: "New York"});
```

<a name="build"></a>
## `build()`

### Description
Builds new instance of `CallOptions`.

### Arguments
none

### Returns
[`CallOptions`](./CallOptions) - instance of `CallOptions`.

### Example
```
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
```