## Introduction

As a meeting SDK User, when I'm connected to a meeting(Scheduled or PMR), I want to be able to:

* **Dial Out** - Ask Webex to call my phone to use my phone as the audio input/output device for a meeting
* **Dial In** - Call in to Webex and use my phone as the audio input/output device for a meeting
* Use the SDK to remotely end the phone call in the two contexts above

All of the above 3 scenarios can be achieved by using following APIs available in meeting SDK. Let's jump on the details how to use them.

## APIs

To know about all the other APIs in the Webex JS SDK, please visit → https://webex.github.io/webex-js-sdk/api

When user wants to **use phone audio for input/output instead of computer audio** then we have the following API provisioned:

### [Use Phone Audio](https://webex.github.io/webex-js-sdk/api/#meetingusephoneaudio)

User can access above API via the meeting object as mentioned below,

```js
 meeting.usePhoneAudio(phoneNumber);
```

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | phoneNumber:string (Optional) |
| **Returns**  | A Promise which resolves once the dial-in or dial-out request has completed, or rejects if it failed |

When a call is made to this API with optional parameter which is phoneNumber then SDK provision a device for calling out which is called _dial out_ on given phone number. Once the user answers the phone call, meeting audio input/output connects on the phone device. If phone number is not provided then SDK provision a device for calling in which is called _dial in_. 

SDK provision only 1 device for dialing in and 1 device for dialing out. Once provisioned, further repeated calls to `usePhoneAudio()` will do nothing. 

## **NOTE**

One important thing to note here is that if a user calls usePhoneAudio API to use phone for audio input/output then **audio(both input-output) remains active on computer as well and we don't disconnect audio from computer**.

The main reason for this is that we want **SDK to remain flexible and allow the client to have both computer audio and phone audio if they want to**. Having said that one issue which can generate is echo problem when audio is active on both computer and phone and both devices are nearby placed. One temporary solution is to mute one device while using other but we have a concrete solution as well if user wants to disconnect computer audio while using phone audio.

### SOLUTION

If a user wants to disconnect computer audio either input or output or both while using phone audio then we have API which can be called:

[Update Audio](https://webex.github.io/webex-js-sdk/api/#meetingupdateaudio)

User can access above API via the meeting object as mentioned below,

```js
 meeting.updateAudio(options);
```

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
| **stream**  | Media stream - Stream that contains the audio track to update |

For eg., if a user wants to disconnect both audio input and output from computer then use following code:

```js
const options = {
  sendAudio: false,
  receiveAudio: false,
  stream
}
 await meeting.updateAudio(options);
```
Audio will be disconnected from computer. User can enable computer audio anytime during the meeting by passing `sendAudio` and `receiveAudio` parameters as true to `updateAudio()` API.

## [Disconnect Phone Audio](https://webex.github.io/webex-js-sdk/api/#meetingdisconnectphoneaudio)

User can access above API via the meeting object as mentioned below,

```js
 meeting.disconnectPhoneAudio();
```

|        |       |
| ------------- | ------------- |
| **Asynchronous**  | Yes  |
| **Parameters**  | None |
| **Returns**  | A Promise which resolves once the phone audio disconnection has completed |

SDK will disconnect a provisioned pstn device when above API is called while using phone audio.

**NOTE**: There is no requirement for leaving a dial out device when a dial in device is provisioned (or vice versa). SDK will automatically leave any active devices when the other type is provisioned. Therefore, at most, there will only be 1 provisioned device in the 'CONNECTED' state. When `disconnectPhoneAudio` is called, SDK will leave whichever type of device that's currently active.

After disconnecting phone audio for meeting, if a user wants to enable computer audio if not enabled already or disconnected while using phone audio, call below API as discussed earlier:

```js
const options = {
  sendAudio: true,
  receiveAudio: true,
  stream
}
 await meeting.updateAudio(options);
```

User will be able to use computer audio for input/output after calling above API.

And the use cases could keep going this way.