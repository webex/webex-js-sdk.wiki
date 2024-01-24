- [Introduction](#introduction)
- [The Meeting Instance](#the-meeting-instance)
- [How to Fetch a Meeting Instance](#how-to-fetch-a-meeting-instance)
- [Joining a Meeting](#joining-a-meeting-1)
  - [The joinOptions Object](#the-joinoptions-object)
  - [Joining without media](#joining-without-media)
  - [Adding media to a meeting](#adding-media-to-a-meeting)
    - [Setting up media streams](#setting-up-media-streams)
    - [The addMedia() method](#the-addmedia-method)
    - [**The LocalStreams object**](#the-localstreams-object)
  - [Updating media to a meeting](#updating-media-to-a-meeting)
    - [The publishStreams() method](#the-publishstreams-method)
    - [The unpublishStreams() method](#the-unpublishstreams-method)
  - [Joining with media](#joining-with-media)
    - [The joinWithMedia() method](#the-joinwithmedia-method)

## Introduction

This documents helps in understanding the Webex Meeting instance in the Webex Meetings SDK. Joining a meeting using the Webex Meetings SDK allows you to participate in video conferences. This documentation will guide you through the process of joining a meeting and cover various scenarios, including joining with or without media, configuring audio and video settings, and screen sharing.

## The Meeting Instance

Before joining a meeting, it's important to understand the concept of the Meeting instance. The Meeting instance represents a specific meeting session within the Webex Meetings SDK. Each meeting has its own Meeting instance, which allows you to interact with and control the meeting's behaviour.

## How to Fetch a Meeting Instance

A Meeting instance is typically created once a meeting is initiated using the Webex Meetings SDK. You can create a Meeting instance as shown in '[Create a Meeting](https://github.com/webex/webex-js-sdk/wiki/Introduction-to-Webex-Meetings#create-a-meeting)' section.

If a meeting was already created one can get it from the meetings object like below with a meetingId. If meeting is already joined in other clients, that meeting can be retrieved from Webex Cloud. Refer '[Sync Meetings](https://github.com/webex/webex-js-sdk/wiki/Introduction-to-Webex-Meetings#syncing-the-meetings-from-webex-cloud)'

```js
const meeting = webex.meetings.getAllMeetings()[meetingId];
```

## Joining a Meeting

Once you have the Meeting instance (`meeting`), you can proceed with joining the meeting.

```js
const join = await meeting.join(joinOptions);
```

This API will be used to specify joining via audio (option: pstn), video, screenshare.

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Asynchronous</strong></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Parameters</strong></td><td style="text-align: left;" class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable"><thead><tr><th style="text-align: left;" class="confluenceTh"><p>Name</p></th><th style="text-align: left;" class="confluenceTh"><p>Description</p></th><th style="text-align: left;" class="confluenceTh"><p>Type</p></th><th style="text-align: left;" class="confluenceTh"><p>Mandatory</p></th></tr></thead><tbody><tr><td style="text-align: left;" class="confluenceTd">joinOptions</td><td style="text-align: left;" class="confluenceTd">A configurable options object for joining a meeting</td><td style="text-align: left;" class="confluenceTd">JoinOptions</td><td style="text-align: left;" class="confluenceTd">No</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Returns</strong></td><td colspan="1" style="text-align: left;" class="confluenceTd">Promise&lt;<span class="inline-comment-marker" data-ref="0d0bb432-dcf0-4d8f-900a-c93aa66cc1ce">JoinResponse</span>&gt;&nbsp;</td></tr></tbody></table>

The JoinResponse contains comprehensive details about the meeting, participants, etc.

### The joinOptions Object

`The joinOptions`  object determines how a participant joins a meeting. It allows developer to customise meeting joining experience. Following are the properties one can include.

| Attribute name          | Description                                                           | Type    | Optional |
| ----------------------- | --------------------------------------------------------------------- | ------- | -------- |
| `resourceId`            | resourceId of the paired device if joining with Device                | String  | Yes      |
| `moveToResource`        | Moves the meeting to the paired device, if set true.                  | Boolean | Yes      |
| `pin`                   | PIN of the Meeting room, if desired to join as host                   | String  | Yes      |
| `moderator`             | Indicate if you are joining as a moderator/host                       | Boolean | Yes      |
| `meetingQuality`        | Customise meeting video quality settings                              | Object  | Yes      |
| `meetingQuality.local`  | Set local video quality. Valid values: "360p","480p","720p" & "1080p" | String  | Yes      |
| `meetingQuality.remote` | Set remote video quality. Valid values: "LOW","MEDIUM" & "HIGH"       | String  | Yes      |
| `rejoin`                | Allow or disallow rejoining the meeting                               | Boolean | Yes      |

**Sample joinOptions Object**

```js
const joinOptions = {
  pin: '123456',
  moderator: false,
  moveToResource: false,
  resourceId: '31c4a552-4167-49ef-8034-c8dc8c5de76f',
  receiveTranscription: false,
  meetingQuality: {
    local: '720p',
    remote: 'HIGH',
  },
  rejoin: false,
};
```

### Joining without media

A participant can join without any media connection initially. However clients can setup the media connection later as needed.

To join a meeting without media, developers can use the following code snippet as a reference:

**Joining meeting without media**

```js
meeting.join().then(() => {
  // Meeting joined successfully
});
```

### Adding media to a meeting

To join with media, developer has to create media streams first, before adding the media to the meeting.

#### Setting up media streams

The MediaStreams can be configured as follows. The below example will show how to create various streams like micrphone, video and screenshare.

```js
const audioVideoConstraints = {
  audio: { deviceId: audioDeviceId },
  video: { deviceId: videoDeviceId },
};

const microphoneStream =
  await webex.meetings.mediaHelpers.createMicrophoneStream(constraints.audio);
const cameraStream = await webex.meetings.mediaHelpers.createCameraStream(
  constraints.video
);
const [localShareVideoStream, localShareAudioStream] =
  await webex.meetings.mediaHelpers.createDisplayStreamWithAudio();
```

For more info on the streams, please refer to the [Media Streams Management](https://github.com/webex/webex-js-sdk/wiki/Streams-and-Effects).

#### The addMedia() method

Once the participant has joined the meeting, participant's media streams can be added using the addMedia() method.

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Asynchronous</strong></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Parameters</strong></td><td style="text-align: left;" class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable"><thead><tr><th style="text-align: left;" class="confluenceTh"><p>Name</p></th><th style="text-align: left;" class="confluenceTh"><p>Description</p></th><th style="text-align: left;" class="confluenceTh"><p>Type</p></th><th style="text-align: left;" class="confluenceTh"><p>Mandatory</p></th></tr></thead><tbody><tr><td style="text-align: left;" class="confluenceTd">addMediaOptions</td><td style="text-align: left;" class="confluenceTd">A configurable media options object which holds information about the local streams</td><td style="text-align: left;" class="confluenceTd"><span style="color: rgb(23,43,77);">AddMediaOptions</span></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Returns</strong></td><td colspan="1" style="text-align: left;" class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

To add media, developer has to configure the streams in the `localStreams` attribute in the `addMediaOptions` parameter.

#### **The LocalStreams object**

The `LocalStreams`  object is a collection of different `LocalStream`  objects that contribute to the media within a meeting context.

`The LocalStream` serves as a common interface implemented by various classes, each representing different types of media streams. The classes which include `LocalMicrophoneStream` , `LocalCameraStream` , `LocalSystemAudioStream` , and `LocalDisplayStream`  implement the `LocalStream`  interface to provide specific functionality for managing various media streams.

The `LocalStreams` contains the following attributes:

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Type</th><th class="confluenceTh">Optional</th></tr><tr><td class="confluenceTd">microphone</td><td class="confluenceTd">LocalMicrophoneStream</td><td class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd">camera</td><td class="confluenceTd">LocalCameraStream</td><td class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd">screenShare.audio</td><td class="confluenceTd">LocalSystemAudioStream</td><td class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd">screenShare.video</td><td class="confluenceTd">LocalDisplayStream</td><td class="confluenceTd">Yes</td></tr></tbody></table>

**Joining meeting with media**

```js
await meeting.join(joinOptions);

await meeting.addMedia({
  localStreams: {
    microphone: microphoneStream,
    camera: cameraStream,
  },
});
```

### Updating media to a meeting

At anytime in the meeting, you can update the media to it. You can either add or remove media by using below APIs.

#### The publishStreams() method

If we already have media added to a meeting, we can add more streams by using the publishStreams() method as follows.

```js
await meeting.publishStreams({camera: cameraStream}));
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Asynchronous</strong></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Parameters</strong></td><td style="text-align: left;" class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable"><thead><tr><th style="text-align: left;" class="confluenceTh"><p>Name</p></th><th style="text-align: left;" class="confluenceTh"><p>Description</p></th><th style="text-align: left;" class="confluenceTh"><p>Type</p></th><th style="text-align: left;" class="confluenceTh"><p>Mandatory</p></th></tr></thead><tbody><tr><td style="text-align: left;" class="confluenceTd">localStreams</td><td style="text-align: left;" class="confluenceTd">A configurable options object for joining a meeting</td><td style="text-align: left;" class="confluenceTd"><a href="#the-localstreams-object">LocalStreams</a></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Returns</strong></td><td colspan="1" style="text-align: left;" class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

#### The unpublishStreams() method

This method is used to stop any of the configured media streams.

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Asynchronous</strong></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Parameters</strong></td><td style="text-align: left;" class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable"><thead><tr><th style="text-align: left;" class="confluenceTh"><p>Name</p></th><th style="text-align: left;" class="confluenceTh"><p>Description</p></th><th style="text-align: left;" class="confluenceTh"><p>Type</p></th><th style="text-align: left;" class="confluenceTh"><p>Mandatory</p></th></tr></thead><tbody><tr><td style="text-align: left;" class="confluenceTd">streams</td><td style="text-align: left;" class="confluenceTd"><p>An array of all the streams that need to be unpublished.<br>A stream can be an object of type <code><a href="#the-localstreams-object">LocalStream</a></code>&nbsp;</p></td><td style="text-align: left;" class="confluenceTd"><span class="inline-comment-marker" data-ref="16de0344-2b4b-4df1-9f3c-f9b5f419dc9e"><code>LocalStream</code>&nbsp;[]</span></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Returns</strong></td><td colspan="1" style="text-align: left;" class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

Here is an example

```js
const streamsToUnpublish = [];

if (localMedia.screenShare.audio) {
  streamsToUnpublish.push(screenShare.audio);
}
if (localMedia.screenShare.video) {
  streamsToUnpublish.push(screenShare.video);
}

if (streamsToUnpublish.length) {
  await meeting.unpublishStreams(streamsToUnpublish);
}
```

### Joining with media

#### The joinWithMedia() method

The `joinWithMedia()` method will facilitate joining the meeting and adding media in a single operation. [The joinOptions Object](#the-joinoptions-object) object and [Setting up media streams](#setting-up-media-streams)

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Asynchronous</strong></td><td style="text-align: left;" class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Parameters</strong></td><td style="text-align: left;" class="confluenceTd"><p class="auto-cursor-target">Options</p><div class="table-wrap"><table class="wrapped confluenceTable"><thead><tr><th style="text-align: left;" class="confluenceTh"><p>Name</p></th><th style="text-align: left;" class="confluenceTh"><p>Description</p></th><th style="text-align: left;" class="confluenceTh"><p>Type</p></th><th style="text-align: left;" class="confluenceTh"><p>Mandatory</p></th></tr></thead><tbody><tr><td style="text-align: left;" class="confluenceTd">joinOptions</td><td style="text-align: left;" class="confluenceTd">A configurable options object for joining a meeting</td><td style="text-align: left;" class="confluenceTd"><a href="#the-joinoptions-object">JoinOptions</a></td><td style="text-align: left;" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">mediaOptions</td><td colspan="1" class="confluenceTd">A configurable options object for setting up media</td><td colspan="1" class="confluenceTd"><a href="#the-addmedia-method">AddMediaOptions</a></td><td colspan="1" class="confluenceTd">No</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><strong>Returns</strong></td><td colspan="1" style="text-align: left;" class="confluenceTd">Promise&lt;JoinResponse&gt;</td></tr></tbody></table>

**Eg. Using joinWithMedia()**

```js
const options = {
  joinOptions: {
    pin: '123456',
    moderator: false,
  },
  mediaOptions: {
    localStreams: {
      microphone: microphoneStream,
      camera: cameraStream,
    },
  },
};

await meeting.joinWithMedia(options);
```

**Note:** If the participant is challeged with a PIN/password or made to wait in lobby, media has to be setup once the participant is added to the meeting. Developers can listen to meeting event ([meeting:self:guestAdmitted](https://webex.github.io/webex-js-sdk/api/#meetingeventmeetingselfguestadmitted)) and perform the next operations like adding media.

Following are the various scenarios where the joinOptions object can vary:

<table class="relative-table wrapped confluenceTable" style="width: 62.682%;"><colgroup><col style="width: 12.8876%;"><col style="width: 58.1395%;"><col style="width: 28.9729%;"></colgroup><tbody><tr><th class="confluenceTh">Scenario</th><th class="confluenceTh">Description</th><th class="confluenceTh">Parameter Requirement</th></tr><tr><td class="confluenceTd">A</td><td class="confluenceTd">Joining own claimed personal meeting room</td><td class="confluenceTd"><p>NA</p></td></tr><tr><td class="confluenceTd">B</td><td class="confluenceTd">Joining other's claimed personal meeting room</td><td class="confluenceTd"><ul><li><code>pin</code>&nbsp; (if desired to join as host, or nullify)</li><li><code>moderator</code>&nbsp;</li></ul></td></tr><tr><td class="confluenceTd">C</td><td class="confluenceTd">Joining an unclaimed personal meeting room</td><td class="confluenceTd"><p><span style="color: rgb(23,43,77);">The join will throw error in this scenario when we try to join without any options. With that as an indication, one can try and pass the respective arguments</span></p></td></tr><tr><td class="confluenceTd">D</td><td class="confluenceTd">Joining any other way (sip, pstn, conversationUrl, link)</td><td class="confluenceTd"><p>Only needed to specify <code>resourceId</code>&nbsp; if joining with a Device</p></td></tr></tbody></table>
