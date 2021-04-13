* [`constructor(identity: string, displayName: string)`](#constructor)
* [`identity(): string`](#identity)
* [`displayName(): string`](#displayName)
\
\
<a name="constructor"></a>
## `constructor(identity, displayName)`

### Description
Creates a new instance of a User using given parameters.

### Arguments
* `identity`: `string` - Representing identity of the registered User.
* `displayName`: `string` - Representing what should be displayed on the device at call receiving end.

### Returns
[`User`](./User) - Created instance.

### Example
```javascript
let registeredUser = new User("Alice", "Alice In Wonderland");
```


<a name="identity"></a>
## `identity()`

### Description
Getter for the `identity` field.

### Arguments
`none`

### Returns
`string` - Value of the `identity` field.

### Example
```javascript
let registeredUser = new User("Alice", "Alice In Wonderland");
console.log(`User registered with identity: ${registeredUser.identity()}`);
```


<a name="displayName"></a>
## `displayName()`

### Description
Getter for the `displayName` field.

### Arguments
`none`

### Returns
`string` - Value of the `displayName` field.

### Example
```javascript
let registeredUser = new User("Alice", "Alice In Wonderland");
console.log(`User registered with display name: ${registeredUser.displayName()}`);
```
