## Introduction

As a meeting SDK User, when I'm connected to a meeting(Scheduled or PMR), I want to be able to:

* **Dial Out** - Ask Webex to call my phone to use my phone as the audio input/output device for a meeting
* **Dial In** - Call in to Webex and use my phone as the audio input/output device for a meeting
* Use the SDK to remotely end the phone call in the two contexts above

All of the above 3 scenarios can be achieved by using the following APIs available in meeting SDK. Let's jump on the details of how to use them.

## APIs

To learn about all the other APIs in the Webex JS SDK, please visit → https://webex.github.io/webex-js-sdk/api

When a user wants to **use phone audio for input/output instead of computer audio** then we have the following API provisioned:

### [Use Phone Audio](https://webex.github.io/webex-js-sdk/api/#meetingusephoneaudio)

User can access the above API via the meeting object as mentioned below,

```js
 await meeting.usePhoneAudio(phoneNumber);

 await meeting.updateAudio({
  sendAudio: false,
  receiveAudio: false,
  stream
});
```

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | phoneNumber:string (Optional) |
| **Returns**  | A Promise which resolves once the dial-in or dial-out request has completed, or rejects if it failed |

When a call is made to this API with an optional parameter which is phoneNumber then SDK provision a device for calling out which is called _dial out_ on the given phone number. Once the user answers the phone call, meeting audio input/output connects to the phone device. If phone number is not provided then SDK provision a device for calling in which is called _dial in_. 

SDK provision only 1 device for dialing in and 1 device for dialing out. Once provisioned, further repeated calls to `usePhoneAudio()` will do nothing. 

## **NOTE**

If you want audio to remain active on computer while using phone audio then don't call the `updateAudio()` API as calling it with params `sendAudio: false` and `receiveAudio:false` will disconnect the audio from computer.

[Update Audio](https://webex.github.io/webex-js-sdk/api/#meetingupdateaudio)

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | options:Object |
| **Returns**  | A Promise |

Parameters - 
options ([Object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object))

| **Name**  | **Description**  |
| ------------- | ------------- |
| **sendAudio**  | boolean - whether to connect/disconnect audio input  |
| **receiveAudio**  | boolean - whether to connect/disconnect audio output|
| **stream**  | Media stream - Stream that contains the audio track to update 

## [Disconnect Phone Audio](https://webex.github.io/webex-js-sdk/api/#meetingdisconnectphoneaudio)

Users can access the above API via the meeting object as mentioned below,

```js
await meeting.disconnectPhoneAudio();
```

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | None |
| **Returns**  | A Promise which resolves once the phone audio disconnection has completed |

SDK will disconnect a provisioned PSTN device when above API is called while using phone audio.

After disconnecting phone audio for meeting, if a user wants to enable computer audio if not enabled already or disconnected while using phone audio, call below API as discussed earlier:

```js
await meeting.updateAudio({
  sendAudio: true,
  receiveAudio: true,
  stream
});
```

Users will be able to use computer audio for input/output after calling the above API.

And the use cases could keep going this way.