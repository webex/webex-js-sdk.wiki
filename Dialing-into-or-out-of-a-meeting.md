* [Introduction](#Introduction)
* [Dialing in or out of the meeting](#dialing-in-or-out-of-the-meeting)
* [Disconnecting the dial-in or dial-out call](#Disconnecting-the-dial-in-or-dial-out-call)

## Introduction

As users of the Meeting SDK, when connected to a meeting, the following capabilities are available:

* Dial Out: Allows the system to call the user's phone, enabling it to be used as the audio input/output device for the meeting.
* Dial In: Permits users to call into Webex and use their phone as the meeting's audio input/output device.

The SDK also provides functionality to remotely end the phone call in both of the above scenarios.

## Dialing in or out of the Meeting

A user can trigger the dial-in or dial-out using the [usePhoneAudio](https://webex.github.io/webex-js-sdk/api/#meetingusephoneaudio) function within the meeting object.
Here is an example:

```js
await meeting.usePhoneAudio(phoneNumber);
```

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | phoneNumber:string (Optional) |
| **Returns**  | A Promise which resolves once the dial-in or dial-out request has completed, or rejects if it failed |

This API supports an optional phoneNumber parameter. When this parameter is provided, the SDK provisions a device for the 'dial out' functionality, which initiates a call to the specified phone number. Upon the user answering this call, the meeting's audio input and output are connected to the phone device. In the absence of a phoneNumber, the SDK defaults to provisioning a device for the 'dial in' functionality.

The SDK is designed to provision only one device each for 'dialing in' and 'dialing out.' Once a device is provisioned, subsequent calls to the usePhoneAudio() method will not result in additional provisioning.

After the usePhoneAudio function successfully completes, the user will be connected to the meeting through both the browser and the dial-in/dial-out device. Consequently, the subsequent step involves updating the meeting object to disable sending and receiving audio via the browser. The process for this update can be followed as demonstrated in the example below.

### Beta & 3.x:
```js
await meeting.updateMedia({
  audioEnabled: false,
});
```

The [updateMedia](https://webex.github.io/webex-js-sdk/api/#meetingupdatemedia) API definition can be found below.

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | options |
| **Returns**  | A Promise |

**options**

| **Name**  | **Description**  |
| ------------- | ------------- |
| **audioEnabled**  | [optional] enables/disables receiving and sending of main audio in the meeting  |
| **videoEnabled**  | [optional] enables/disables receiving and sending of main video in the meeting |
| **shareEnabled**  | [optional] enables/disables receiving and sending of screen share in the meeting |

### SDK 2.x

```js
await meeting.updateAudio({
  sendAudio: false,
  receiveAudio: false,
  stream
});
```
The [updateAudio](https://webex.github.io/webex-js-sdk/api/#meetingupdateaudio) API definition can be found below.

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | options |
| **Returns**  | A Promise |
**options**

| **Name**  | **Description**  |
| ------------- | ------------- |
| **sendAudio**  | boolean - whether to connect/disconnect audio input  |
| **receiveAudio**  | boolean - whether to connect/disconnect audio output|
| **stream**  | Media stream - Stream that contains the audio track to update |


## Disconnecting the dial-in or dial-out call

A user can disconnect the dial-in or dial-out using the [disconnectPhoneAudio](https://webex.github.io/webex-js-sdk/api/#meetingdisconnectphoneaudio) function within the meeting object.
Here is the example:

```js
await meeting.disconnectPhoneAudio();
```

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | None |
| **Returns**  | A Promise which resolves once the phone audio disconnection has completed |

The SDK will automatically disconnect a provisioned PSTN device.
If, after disconnecting the phone audio for a meeting, a user wishes to enable computer audio (assuming it was not already enabled or was disconnected during the use of phone audio), they should call the API outlined below:

### Beta & SDK 3.x
```js
await meeting.updateMedia({
  audioEnabled: true,
});
```

### SDK 2.x
```js
await meeting.updateAudio({
  sendAudio: true,
  receiveAudio: true,
  stream
});
```