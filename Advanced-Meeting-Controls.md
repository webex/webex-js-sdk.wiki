- [Introduction](#introduction)
- [Available Controls](#available-controls)
- [Screen Recording](#screen-recording)
  - [Start a Recording](#start-a-recording)
  - [Pause a Recording](#pause-a-recording)
  - [Resume a Recording](#resume-a-recording)
  - [Stop a Recording](#stop-a-recording)
- [Lock Meeting](#lock-meeting)
  - [Locking a meeting](#locking-a-meeting)
  - [Unlocking a meeting](#unlocking-a-meeting)
- [Sending DTMF Tones](#sending-dtmf-tones)
- [Transcription](#transcription)
  - [Transcription Socket Connection](#transcription-socket-connection)
  - [Enable Transcription](#enable-transcription)
  - [Set Caption & Spoken Languages](#set-caption-&-spoken-language)
  - [Start Receiving Transcription](#start-receiving-transcription)
  - [Change the Spoken Language](#change-the-spoken-language)
  - [Change the Caption Language](#change-the-caption-language)
  - [Stop Receiving Transcription](#stop-receiving-transcription)
- [Using Phone Audio](#using-phone-audio)
- [Effects: Meeting Audio \& Video](#effects-meeting-audio--video)

## Introduction

This wiki discusses some of the advanced meeting controls available in the Webex Web SDK for Meetings.

## Available Controls

The advanced meeting controls can be classified as follows,

- Screen Recording
- Lock a Meeting
- Send DTMF tones
- Transcription
- Using a Phone audio
- Effects for Audio and Video.

## Screen Recording

Once the meeting is [created](https://github.com/webex/webex-js-sdk/wiki/Introduction-to-Webex-Meetings#create-a-meeting) and [joined](https://github.com/webex/webex-js-sdk/wiki/Joining-a-Meeting), the screen recording controls shall be invoked.

### Start a Recording

To start a recording, the following API available in a meeting object needs to be called,

```js
await meeting.startRecording();
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" title="Background colour : Light grey 100%"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" title="Background colour : Light grey 100%"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" title="Background colour : Light grey 100%"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

### Pause a Recording

When the recording has already started, one can pause and resume the recording. Below is a code example of how to do that,

```js
await meeting.pauseRecording();
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

### Resume a Recording

A recording that is started and then paused can be resumed using the following API,

```js
await meeting.resumeRecording();
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

### Stop a Recording

A recording that is started can be stopped as shown below,

```js
await meeting.stopRecording();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

## Lock Meeting

A meeting is locked means that no other participant could join the meeting unless let in. A meeting can be locked only by a participant who is also a moderator of the meeting.

### Locking a meeting

To lock a meeting, the following API needs to be invoked,

```js
await meeting.lockMeeting();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

### Unlocking a meeting

To unlock a locked meeting, the following API needs to be invoked,

```js
await meeting.unlockMeeting();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

## Sending DTMF Tones

The meetings SDK can be used to send DTMF tones in a meeting and it can be done as follows,

```js
await meeting.sendDTMF(DTMFStringToBeSent);
```

<table class="relative-table wrapped confluenceTable" style="width: 50.1908%;"><colgroup><col style="width: 15.2284%;"><col style="width: 84.7716%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh">Sl. No</th><th colspan="1" class="confluenceTh">Parameter Name</th><th class="confluenceTh">Parameter Type</th><th class="confluenceTh">Mandatory</th><th class="confluenceTh">Description</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">DTMFStringToBeSent</td><td class="confluenceTd">String</td><td class="confluenceTd">Yes</td><td class="confluenceTd"><p class="p1">This String represents the DTMF tone to be sent</p></td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

## Transcription

The meeting transcription happens at the backend and this transcription can be received by listening to an event on the meetings SDK. To start receiving transcription,

* The user should initialise the Webex object with `enableAutomaticLLM` meeting config
* The meeting host should have the Webex Assistant enabled
* The user should have joined the meeting

### Transcription Socket Connection
The Webex Meetings SDK will automatically establish this socket connection when a user initialises the Webex object with the following config,
```
webex.init({
    meetings: {
       enableAutomaticLLM: true
    }
});
```
When this is set, when the user joins a meeting, a web socket connection is established between the Browser and the Webex Transcription backend.

#### Transcription Connected Event
To know if the socket connection is successfully established, the following event should be listened to,
```
meeting.on('meeting:transcription:connected', () => {
    console.log('Transcription Websocket is connected');
});
```
This event will be useful for any apps that wants to turn on transcription by default. (i.e), the app can start the transcription after receiving this event.

### Enable Transcription

To start receiving transcription while in a meeting, use the code snippet below.

```js
await meeting.startTranscription(options);
```

This table covers details about the options.

| Parameter Name | Description                                                      | Required | Sample value                 | Type   | 
|----------------|------------------------------------------------------------------|----------|------------------------------|--------|
| options        | Configuration object to be provided while starting transcription | No       | `{ spokenLanguage?: String}` | Object |


### Set Caption & Spoken Languages

When you start the transcription, you will receive the event highlighted below. The payload contains a list of supported Spoken and Caption Languages.
```js
meeting.on('meeting:receiveTranscription:started', (payload) => {
      console.log(payload.captionLanguages);
      console.log(payload.spokenLanguages);
});
```
The captionLanguages and spokenLanguages are two arrays that contain the language code for the supported languages. The Language Codes conform with the [ISO 639 language code](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes).

### Start Receiving Transcription

Listen to the event highlighted below. The payload contains the captions from the meeting audio.

```js
meeting.on('meeting:caption-received', (payload) => {
      //use payload to display captions
});
```

#### Example of a payload

Here's the example of the payload received from the meeting audio.
```js
{
    "captions": [
        {
            "id": "88e1b0c9-7483-b865-f0bd-a685a5234943",
            "isFinal": true,
            "text": "Hey, everyone.",
            "currentSpokenLanguage": "en",
            "timestamp": "1:22",
            "speaker": {
                "speakerId": "8093d335-9b96-4f9d-a6b2-7293423be88a",
                "name": "Name"
            }
        },
        {
            "id": "e8fd9c60-1782-60c0-92e5-d5b22c80df2b",
            "isFinal": true,
            "text": "That's awesome.",
            "currentSpokenLanguage": "en",
            "timestamp": "1:26",
            "speaker": {
                "speakerId": "8093d335-9b96-4f9d-a6b2-7293423be88a",
                "name": "Name"
            }
        },
        {
            "id": "be398e11-cf08-92e7-a42d-077ecd60aeea",
            "isFinal": true,
            "text": "आपका नाम क्या है?",
            "currentSpokenLanguage": "hi",
            "timestamp": "1:55",
            "speaker": {
                "speakerId": "8093d335-9b96-4f9d-a6b2-7293423be88a",
                "name": "Name"
            }
        },
        {
            "id": "84adc1a7-b3c3-5a49-0588-aa787b1437eb",
            "isFinal": true,
            "translations": {
                "en": "What is your name?"
            },
            "text": "आपका नाम क्या है?",
            "currentSpokenLanguage": "hi",
            "timestamp": "2:11",
            "speaker": {
                "speakerId": "8093d335-9b96-4f9d-a6b2-7293423be88a",
                "name": "Name"
            }
        },
        {
            "id": "84c89387-cd5d-ce15-1867-562c0a91155f",
            "isFinal": true,
            "translations": {
                "hi": "तुम्हारा नाम क्या है?"
            },
            "text": "What's your name?",
            "currentSpokenLanguage": "en",
            "timestamp": "2:46",
            "speaker": {
                "speakerId": "8093d335-9b96-4f9d-a6b2-7293423be88a",
                "name": "Name"
            }
        }
    ],
    "interimCaptions": {
        "88e1b0c9-7483-b865-f0bd-a685a5234943": [],
        "e8fd9c60-1782-60c0-92e5-d5b22c80df2b": [],
        "be398e11-cf08-92e7-a42d-077ecd60aeea": [],
        "84adc1a7-b3c3-5a49-0588-aa787b1437eb": [],
        "84c89387-cd5d-ce15-1867-562c0a91155f": []
    }
}
```

### Change the Spoken Language

During the meeting, if you'd like to change the spoken language, use the function below.

```js
const currentSpokenLanguage = await meeting.setSpokenLanguage(selectedLanguage);
```

You choose the selectedLanguage as the language code when you start the transcription. If you select the spoken language and speak in that language, the system displays the caption in the same language. 
If you set the caption language to a different language at any point, a user speaking in this new language will see the caption in that different language.

### Change the Caption Language

During the meeting, if you'd like to change the caption language, use the function below.

```js
const currentCaptionLanguage = await meeting.setCaptionLanguage(selectedLanguage);
```

In this API, the user chooses the selectedLanguage as the language code, which the system receives at the start of the transcription. When you choose the caption language, the system will translate any speech, no matter the language, into this selected language.

### Stop Receiving Transcription

To stop receiving the transcription from the SDK, use the function below.

```js
meeting.stopTranscription();
```

## Using Phone Audio

In a meeting, when the audio is not clear or there are troubles in using the device audio (Desktop app, Mobile app, or Web app), Webex offers to dial-in to the meeting via PSTN calls. The following are the available controls,

- Use Phone Audio
- Disconnect Phone Audio

More information about this control and usage can be found at: [Webex Web SDK Wiki: Use phone audio for SDK meeting Dial IN OUT](https://github.com/webex/webex-js-sdk/wiki/Dialing-into-or-out-of-a-meeting)

## Effects: Meeting Audio & Video

On the Webex Meetings, there are three effects offered right now:

- Background Noise Removal for Webex Audio
- Background Blur for Webex Video
- Virtual Background for Webex Video

To enable these in a meeting, one needs a valid Webex access token. More information about these features and their usage can be found here: [Webex Web SDK Wiki: Audio & Video Effects](https://github.com/webex/webex-js-sdk/wiki/Streams-and-Effects).
