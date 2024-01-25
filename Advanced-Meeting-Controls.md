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
  - [How to enable a meeting to receive transcription?](#how-to-enable-a-meeting-to-receive-transcription)
  - [Start Receiving Transcription](#start-receiving-transcription)
  - [Stop Receiving Transcription](#stop-receiving-transcription)
- [Using Phone Audio](#using-phone-audio)
- [Effects: Meeting Audio \& Video](#effects-meeting-audio--video)

## Introduction

This is a wiki that discusses some of the advanced meeting controls available in the Webex Web SDK for Meetings.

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

- The Webex Assistant needs to be enabled in a meeting
- The Meeting should also be enabled to receive transcription

### How to enable a meeting to receive transcription?

A meeting shall be enabled to receive transcription at the time of [joining a meeting](https://github.com/webex/webex-js-sdk/wiki/Joining-a-Meeting) as shown below,

```js
await meeting.join({ receiveTranscription: true });
```

### Start Receiving Transcription

A meeting can start receiving transcription information from the Webex backend by subscribing to the following event,

```js
const transcriptionContent = document.getElementById('transcript-content');
meeting.on('meeting:receiveTranscription:started', (payload) => {
  transcriptionContent.innerHTML += `\n${JSON.stringify(payload)}`;
});
```

In this event, the payload we receive is a transcription string.

### Stop Receiving Transcription

A meeting transcription can be stopped as mentioned below,

```js
meeting.stopReceivingTranscription();
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">No</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">None</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">undefined</td></tr></tbody></table>

When the Webex backend stops sending transcription, the `meeting:receiveTranscription:stopped` event will be triggered and it can be listened to as shown below:

```js
const transcriptionContent = document.getElementById('transcript-content');
meeting.on('meeting:receiveTranscription:stopped', () => {
  transcriptionContent.innerHTML = '';
});
```

(**Note -** The transcription sending is understood to be stopped only after the above event is received)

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
