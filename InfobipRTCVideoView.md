* [`streamId`](#streamId)
\
\
<a name="streamId"></a>
## `streamId`

### Description
Render local or remote stream to this view component.

### Arguments
* `id`: `string` - `local` for local stream and `remote` for remote stream.

### Returns
React Component

### Example
```html
<View>
    <InfobipRTCVideoView streamId="local"/>
</View>
<View>
    <InfobipRTCVideoView streamId="remote"/>
</View>
```
