# Getting started!

## Installation

Available with npm

```shell
npm install --save @dfodev/ash
```

## Quick start

```javascript
// Import module
let Ash = require('@dfordev/ash');

// Create an Ash object
let ash = new Ash();

// Add routes
ash
    // You need to add Alexa Discovery at leat
    .route('Alexa.Discovery', 'Discover', (request: Alexa.Request.Request, responseBuilder: AlexaResponseBuilder) => {
        responseBuilder.payload({
            endpoints: devices
        });
        return Promise.resolve(responseBuilder);
    })
    // Then add response according to input directive
    // Complete list of alexa directive are [here](https://developer.amazon.com/docs/device-apis/alexa-interface.html)
    // First argument filter the namespace (null for all namespace)
    // Second argument filter the name (null for all name)
    // Third argument is the method that will be called 
    .route('Alexa.PowerControl', 'TurnOn', (request: Alexa.Request.Request, responseBuilder: AlexaResponseBuilder) => {
        // Get the endpoint id 
        if (!request.directive.endpoint){
            throw new Error('Missing appliance Id');
        }
        let endpointId = request.directive.endpoint.endpointId;

        // Do your magic here 
        // For example, send and mqtt message to your device to turn it on
        // ...

        // If you want to return a success message just call: 
        responseBuilder.success();

        // If you want to return an error message just call:
        // Complete list of Alexa response error type is [here](https://developer.amazon.com/docs/device-apis/alexa-errorresponse.html#error-type-values)
        responseBuilder.error(Ash.Alexa.Response.ErrorTypes.INTERNAL_ERROR, 'Your custom message');

        return Promise.resolve(responseBuilder.success());
    })
    // Add any other route their
    .route('Alexa.PowerControl', 'TurnOff', (request: Alexa.Request.Request, responseBuilder: AlexaResponseBuilder) => {
        return Promise.resolve(responseBuilder.success());
    });
```