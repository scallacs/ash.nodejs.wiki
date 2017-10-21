# Response Builder

Response builder allow you to easily build the expected alexa response according to the input directive.

## API

### success()

```javascript
responseBuilder.success();
```

### error(Ash.Alexa.Response.ErrorTypes, string, Object?)


```javascript
responseBuilder.error(Ash.Alexa.Response.ErrorTypes, string, Object?);

```

### payload(): write payload

TODO

### raw(): Manipulate the message format

```javascript
let rawResponse = responseBuilder.raw();
// Edit 
rawResponse['newAttribute'] = 'value';

// 
```` 