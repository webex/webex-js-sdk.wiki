> ### Table of Contents
> *   [Introduction](#introduction)  
> *   [Access Token](#access-token)
> *   [Authorization with Webex Calling](#authorization-with-webex-calling)
>     *   [How to obtain a line object?](#how-to-obtain-a-line-object)
>     *   [Device Registration](#device-registration)
>         *   [Registering a device](#registering-a-device)
>         *   [How to know if the device registration was successful?](#how-to-know-if-the-device-registration-was-successful)
>     *   [Device De-Registration](#device-de-registration)
>         *   [Deregistering a device](#deregistering-a-device)
>         *   [How to know if the device de-registration was successful?](#how-to-know-if-the-device-de-registration-was-successful)
>     *   [Other Device Registration related events](#other-device-registration-related-events)
>         *   [The "Connecting" event](#the-connecting-event)
>         *   [The "Error" event](#the-error-event)

## Introduction

Authorization and device creation are crucial initial steps in leveraging the full capabilities of the SDK. Authorization ensures secure access and permissions for developers, while device creation establishes the necessary endpoint for enabling voice and video communication features in your application.

## Access token

Developers can efficiently obtain an access token by leveraging Common Identity, which employs the OAuth 2.0 authorization framework for secure and standardized token-based authentication. To kickstart the OAuth 2.0 flow, you can refer to the developer.webex.com website where detailed documentation and interactive tools guide you through the necessary steps, such as user consent and redirection, to generate a short-lived authorization code.

For instance, after receiving the authorization code, you can use the following example API call to exchange it for an access token:

```bash
curl -X POST https://webexapis.com/v1/access_token \
  -d "grant_type=authorization_code" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "code=AUTHORIZATION_CODE" \
  -d "redirect_uri=YOUR_REDIRECT_URI"
```

Once you obtain the access token, it acts as the credential for secure API interactions with various Webex services, including the `CallingClient` module. The developer.webex.com website serves as a comprehensive resource throughout this OAuth 2.0 process, enabling you to seamlessly integrate Webex features into your application while mitigating security concerns.

More details about logging in with Webex can be found [here](https://developer.webex.com/docs/login-with-webex).

**Note**: In order to authorize with Webex Calling, a developer must select the appropriate scopes while creating the Integration, or pass these scopes if directly creating an access token. [Scopes](https://developer.webex.com/docs/integrations#scopes) define the level of access that an integration requires. Webex Calling requires these scopes:
* spark:webrtc_calling
* spark:calls_read
* spark:calls_write
* spark:xsi 

## Authorization with Webex Calling

Registering an endpoint with Webex Calling is a pivotal step in authorizing a user to access voice and video communication features. Once the user is provisioned in an organization licensed for Webex Calling, the `CallingClient` module can be used to initiate the registration process. This involves obtaining an access token via OAuth 2.0 authentication. Upon successful authentication, the `CallingClient` module registers the endpoint, thereby enabling it to place and receive calls through the Webex cloud. Once registration is complete, the SDK automatically sends requests at regular intervals to maintain the endpoint's active registration status.

Additional details regarding the registration process can be found below.

How to obtain a line object?
----------------------------

A line object is created at the time of the `callingClient` initialization itself. It can be obtained by fetching the list of all the lines using `getLines` method in the callingClient module. However, the SDK only supports a single line at the moment.

For example,

```js
const callingClient  = calling.callingClient;
const lines = callingClient.getLines();
```

This `lines` would be an object with keys being the `lineId` of each line and values being the line Objects themselves.

(**Note -** Please refer to [the getting started documentation](https://github.com/webex/webex-js-sdk/wiki/Quickstart-Guide-(Calling)) to know the creation & initialization of the Calling object. The above is just a pseudocode to indicate `callingClient` would be part of the main `calling` object)

Each of the line objects would contain various information as listed below,

|Properties|Type|Description|
| --- | --- | --- |
| lineId | string<uuid> | Unique ID provisioned per line in order to distinguish and identify them within the application |
| mobiusDeviceId | string<uuid> | Unique ID provisioned per line for communication between the SDK and the backend |
| phoneNumber | string | External number per line |
| extension | string | Internal number per line |
| status | string | Registration status of the line(Initially set to inactive) |
| sipAddresses | string\[\] | Address provided by Webex Calling when the line is registered |
| voicemail | string | Voicemail Pilot number for each line |
| lastSeen | string | Last interaction of the line with Webex Calling |
| keepaliveInterval   | number | Time interval after which registration for a line expires |
| callKeepaliveInterval | number | Interval within which the Calling SDK needs to send a ping to keep the call alive on Webex Calling |
| rehomingIntervalMin | number | Minimum interval for the Line to return to primary Webex Calling server |
| rehomingIntervalMax | number | Maximum interval for the Line to return to primary Webex Calling server |
| voicePortalNumber | number | This is being used for Contact Center |
| voicePortalExtension | number | This is being used for Contact Center |

Device Registration 
--------------------

### Registering a device

The line object can be used in performing various line operations including device registration. The device registration process can be begun by doing the following,

```js
line.register();
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">No</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">No parameters required</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">undefined</td></tr></tbody></table>

Please note that the above method only begins the registration process. It does not mean the registration is complete.

### How to know if the device registration was successful?

The `register`  method only begins the registration process. To know if the device registration is successful, one has to listen to the following event,

```js
line.on('registered', (line: ILine) => {
    // Store the line registration details
}
```

With the help of this event, one can know the successful registration of the device and the line information. Please note that the event subscription should happen before making the register call.

Device De-Registration
----------------------

### Deregistering a device

The device can similarly be de-registered using the line object as follows,

```js
line.deregister();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Asynchronous</strong></td><td style="text-align: left;" class="confluenceTd">No</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Parameters</strong></td><td style="text-align: left;" class="confluenceTd">No parameters required</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Returns</strong></td><td colspan="1" style="text-align: left;" class="confluenceTd">undefined</td></tr></tbody></table>

Please note that the above method only begins the de-registration process. It doesn't mean that the device is deregistered.

### How to know if the device de-registration was successful?

The `register`  method only begins the registration process. To know if the device registration is successful, one has to listen to the following event,

```js
line.on('unregistered', () => {
    // Add any action that should happen after a line is unregistered
}
```

With the help of this event, one can know the successful deregistration of the device. Please note that the event subscription should happen before making the deregister call.

Other Device Registration related events
----------------------------------------

### The "Connecting" event

By listening to this event, the app can know the status of the line whether it's connecting or not once the registration call is made. 

```js
line.on('connecting', () => {
    // Store the line registration details
}
```

This event does not have any payload. If the event listener is triggered, it means the line is connecting.

### The "Error" event

By listening to this event, the app can know the status of the line and whether an error has occurred during the registration process.

```js
line.on('error', (error) => {
    // Try to re-connect and/or show error to end user
}
```

This event would be received with an error payload. If this event listener is triggered, it means the line connection has one of the following errors,

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">status</th><th class="confluenceTh">type</th><th class="confluenceTh">msg</th></tr><tr><td colspan="1" class="confluenceTd">inactive</td><td colspan="1" class="confluenceTd">registrationError</td><td colspan="1" class="confluenceTd"><span style="color: rgb(23,43,77);">Device limit exceeded. User already logged in at a different device.</span></td></tr><tr><td colspan="1" class="confluenceTd">inactive</td><td colspan="1" class="confluenceTd">registrationError</td><td colspan="1" class="confluenceTd"><span style="color: rgb(23,43,77);">Device not found.</span></td></tr><tr><td colspan="1" class="confluenceTd">inactive</td><td colspan="1" class="confluenceTd">tokenError</td><td colspan="1" class="confluenceTd"><span style="color: rgb(23,43,77);">Token expired. Authentication/Authorization error.</span></td></tr></tbody></table>

 An example error object would look like this:

```json
{
	"status": "inactive",
	"type": "tokenError",
	"msg": "Token expired. Authentication/Authorization error."
}
```

Pseudocode for line registration implementation from the application side:

```
let callingClient;
let lines;
const calling = new Calling(webexConfig, callingConfig);
calling.on(“calling:ready”, () => {
    calling.register().then(() => {
        callingClient = calling.callingClient;
        lines = callingClient.getLines();
    });
});
{lines.map((line: ILine) => (
    <RegisterLines line={line} />
))};
const RegisterLines: React.FunctionComponent<> = ({line}) => {
    useEffect(() => {
        line.register();
        line.on(“line:registered”, handleRegisterSuccess);
        line.on(“line:connecting”, handleRegisterInProgress);
        line.on(“line:unregistered”, handleUnregister);
        line.on(“line:incoming_call”, handleIncomingCall);
        line.on(“line:error”, handleLineError);}, 
    [line]);
    return <div />
}
export default RegisterLines;
```