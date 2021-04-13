* [`setVideo(video: boolean)`](#setVideo)
* [`setCustomData(customData: any)`](#setCustomData)
* [`build()`](#build)
\
\
<a name="setVideo"></a>
## `setVideo(video)`

### Description
Setter for the `video` field. 

### Arguments
`video`: `boolean` - `true` if the video should be enabled. Disabled by default.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example
```javascript
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setVideo(true);
```


<a name="setCustomData"></a>
## `setCustomData(customData)`

### Description
Setter for the `customdata` field. 

### Arguments
`customData`: `any` - Object containing custom additional information. Empty by default. 
This object will be forwarded to the other peer in the incoming call event.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example
```javascript
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setCustomData({city: "New York"});
```


<a name="build"></a>
## `build()`

### Description
Builds a new instance of the `CallOptions`.

### Arguments
`none`

### Returns
[`CallOptions`](./CallOptions) - Instance of the `CallOptions`.

### Example
```javascript
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
```
