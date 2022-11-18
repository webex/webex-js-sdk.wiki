#  **_Coming Soon (WIP)_**

# Introduction 
This wiki explains the Video resolutions & layout for incoming and outgoing videos in the SDK.
By bringing this feature we are resolving the problems of providing the Best and HIGH (1080p) possible resolution.

As part of this feature we have exposed the ability to developers to choose the desired resolution in sending & receiving the video streams, when joining the meeting or even mid-meeting if desired.


# Pre-requisites
You need to have the following pre-requisites. 

[TODO] A developer can choose the resolution the before he creates the meeting or joins it using 
`webex.meetings.getUserMedia()`
There is two scenarios 1) User can create track using (before join) `webex.meetings.media.getUserMedia()` or (after create)`meeting.getMediaStreams`

The meeting, should be created & joined,
should have attached media tracks (particularly video),

device camera should **support full HD (1080p)** in order to support the feature, if not it will downscale to maximum supported resolution.

[TODO] Provide a link to check if you have FHD support https://webcamtests.com/resolution

Also, please ensure the SDK version is **_Coming Soon (WIP)_**.


# Resolution

## Remote Resolution
This is the resolution of remote user received on your end. The quality of video received depends on other video settings such as bitrate, frame rate along with other environment factors such as network bandwidth, device capabilities etc.

note: its not always guaranteed that you will receive the exact resolution you asked for due to network constraints 

## Supported Resolution (Receiving)
SDK provides following options from video profile to choose from.

Video Profile (Level) | Resolution (Width x Height) | Frame Rate (fps) | Chrome | Firefox | Safari
-- | -- | -- | -- | -- | --
HIGH | 1920 × 1080 | 30 | ✓ | ✓ | ✓
MEDIUM | 1280 × 720 | 30 | ✓ | ✓ | ✓
LOW | 640 × 480 | 30 | ✓ | ✓ | ✓


## API
To know about all the other APIs in the Webex JS SDK, please visit → [https://webex.github.io/webex-js-sdk/api/](https://webex.github.io/webex-js-sdk/api/)

Use below API to set remote video resolution.

Set Remote Resolution
```js
meeting.setRemoteQualityLevel("HIGH");
```
```js
meeting.setRemoteQualityLevel("LOW");
```
[TODO]: This will only work if the remote user is sending resolution higher then the asked resolution

* Change in the resolution takes time to update as it upgrades/downgrades gradually depending on the quality of network.
* To check what resolution is being received, one can use meeting.mediaProperties.remoteVideoTrack.getSettings()


## Constraints
* Device's camera should support full HD (1080p) capture in order to support the feature
* If the device does not support full HD (1080p) it will downscale to maximum supported resolution

## Metrics

Sender Resolution (Local Resolution) | Change in Remote Resolution | Expected Remote Resolution | Actual Remote Resolution | Comment
-- | -- | -- | -- | --
1080p | 1080p | 1080p | 1080p |  
  | 720p | 720p | 720p |  
  | 480p | 480p | 480p |  
720p | 1080p | 720p | 720p, 1080p |  
  | 720p | 720p | 720p |  
  | 480p | 480p | 480p |  
480p | 1080p | 480p | 1200p 30fps |  
  | 720p | 480p | 480p |  
  | 480p | 480p | 480p |  
360p | 1080p | 360p | 1080p 30fps |  
  | 720p | 360p | 720p 30fps |  
  | 480p | 360p | 360p |  


## Local Resolution
This section tells about what resolution SDK supports while sending video and what restrictions currently we have on different browsers.

The sharpness, smoothness, and overall quality of the video are directly linked to the frame rate, bitrate and other video settings.
Below is the table which specifies different resolutions settings available currently in SDK.

### Supported Resolution Table  (Sending)

Video SDK provides a selection of video dimensions to choose from.
Video Profile | Resolution (Width×Height) | Frame Rate (fps) | Chrome | Firefox | Safari
-- | -- | -- | -- | -- | --
360p | 640 × 360 | 30 | ✓ | ✓ | ✓
480p | 640 × 480 | 30 | ✓ | ✓ | ✓
720p | 1280 × 720 | 30 | ✓ | ✓ | ✓
1080p | 1920 × 1080 | 30 | ✓ | ✓ | ✓

Default resolution for sending video is 720p. You can upgrade or downgrade video resolution from the available dropdown values listed above.

User can use below listed API to set video resolution while sending local video.

Set Local Video Quality
```js
meeting.setLocalVideoQuality(level);
```

Parameter level for above api is one of the values from available supported resolution which are: ['360p', '480p', '720p', '1080p'].


### Custom resolution

SDK supports developers to pass their own set of custom video resolution settings(refer [this](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia#parameters) for different values and combinations for video) to get desired video resolution instead of selecting from pre defined resolutions.

To use custom resolution, first set localQualityLevel by calling below method with desired video resolution. For eg., to set video resolution as 400p x 200p(width x height), then

```js

meeting.setLocalQualityLevel("200p")

```

This will set localQualityLevel as your desired 200p and then call getMediaStreams method to set your video resolution as desired like,
```js
const mediaDirection={
    sendAudio: true,
    sendVideo: true,
    sendShare: false 
};
 
 [TODO]: mention Frame rate and other audio constraints also
const audioVideo = {
      video: {
        width: {
          max: 400,
          ideal: 400
        },
        height: {
          max: 200,
          ideal: 200
        }
      }
    };
 
const stream = await getMediaStreams(mediaDirection,audioVideo);
 
await meeting.updateVideo({
   sendVideo: true,
   receiveVideo: true,
   stream: stream.localStream
})
```

After we get stream value from getMediaStreams call, update video by calling updateVideo method with stream value.

This will set local video resolution with quality level as 200p.

<img width="865" alt="Screenshot 2022-10-12 at 6 23 23 PM" src="https://user-images.githubusercontent.com/3918217/201981489-8c1e7952-c32d-42e0-b0bc-98b5b9fd8ebf.png">

_Screenshot is added from our [Kitchen Sink app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/)._

## System constraints and restrictions
There are some restrictions which currently affect requested video resolution while sending video which is listed below:-

* The camera used to capture video must be of sufficiently good quality. If the user's hardware does not capture the visual information in suitably high definition, it limits the quality of video that is available to the remote user. For eg., if a user sets video quality to full HD (1080p) while device supports resolution only till 720p (HD) then SDK will automatically downscale the video quality to 720p instead of requested full HD (1080p) resolution. We log following error while this happens,

 ```js
 Logger.error(‘Local video quality of 1080p not supported, downscaling to highest possible resolution of 720p’)
 ```
* Users can check the values or range of values based upon the device or MediaStreamTrack using [getCapabilities()](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/getCapabilities) method which tells what the browser's or device/video track capabilities are. 
To get the current values of what video resolution is being sent to remote user currently then use [getSettings](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/getSettings)() method.


* Bandwidth and stability of network connection limits the quality of video that is available to the remote user if the network quality goes up and down. Also there’s a slight delay between switching to requested higher resolution video from current lower resolution video.


## Setting the media quality
Local & remote media quality which we set in the SDk meetings, meeting.mediaProperties will give you the all MediaProperties info.
 ```js
meeting.mediaProperties.localQualityLevel
meeting.mediaProperties.remoteQualityLevel
 ```

Default setting for local & remote quality levels are mentioned below -
 ```js
this.localQualityLevel = options.localQualityLevel || QUALITY_LEVELS['720p'];
this.remoteQualityLevel = options.remoteQualityLevel || QUALITY_LEVELS.HIGH;
 ```

Default setting for resolution (video) & screen resolution (screen share) are mentioned below -
 ```js
resolution: {
  maxWidth: 1280,
  maxHeight: 720,
  idealWidth: 1280,
  idealHeight: 720
},
screenResolution: {
  maxWidth: 1920,
  maxHeight: 1080,
  idealWidth: 1920,
  idealHeight: 1080
}
 ```


# Layout

## API
To know about all the other APIs in the Webex JS SDK, please visit → [https://webex.github.io/webex-js-sdk/api/](https://webex.github.io/webex-js-sdk/api/)

Uses below API to change layout type for the current meeting for the specific participant/device only
```js
changeVideoLayout(layoutType, renderInfo = {})
 ```

## Layout Types
There are 5 layout types available in meetings, we can check that in our public [Kitchen Sink app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/). Types with screenshots are added below -

### Single
![image2022-10-11_16-8-50](https://user-images.githubusercontent.com/3918217/201982672-44b20242-e2f7-40c3-ac1d-7d5f6d9f1613.png)

### Equal 
<img width="768" alt="image2022-10-11_16-7-58" src="https://user-images.githubusercontent.com/3918217/201982733-a263930e-78f8-4beb-b58f-3cc07c2aadee.png">

### Active Presence
<img width="768" alt="image2022-10-11_16-8-34" src="https://user-images.githubusercontent.com/3918217/201982808-9d85ca70-8902-4287-9f3b-bbaf36ad2dc5.png">

### Prominent
<img width="765" alt="image2022-10-11_16-8-23" src="https://user-images.githubusercontent.com/3918217/201982863-95d0de1a-5a03-4fcf-9bf4-f59e39395916.png">

### One+N
<img width="766" alt="image2022-10-11_16-8-14" src="https://user-images.githubusercontent.com/3918217/201982982-05afbe38-12b5-4431-b4ab-285aba3ac349.png">

_Screenshots are added from our [Kitchen Sink app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/)._

REMOTE_VIDEO_CONSTRAINTS 
```js
/**
 * Max frame sizes constraints based on h264 configs
 * https://en.wikipedia.org/wiki/Advanced_Video_Coding
 */
 
export const REMOTE_VIDEO_CONSTRAINTS = {
  MAX_FS: {
    [QUALITY_LEVELS.LOW]: 1620,
    [QUALITY_LEVELS.MEDIUM]: 3600,
    [QUALITY_LEVELS.HIGH]: 8192
  }
};
 ```

## Metrics

Resolution | layout type | Width | Height | Actual (Remote video) | Comments
-- | -- | -- | -- | -- | --
360p | 'Single' | 640 | 360 | 360p |  
360p | 'Equal' | 640 | 360 | 360p | 
360p | 'Prominent', 'One+N', & 'Active Presence' | 640 | 360 | 360p |  
480p | 'Single' | 640 | 480 | 1200p |  
480p | 'Equal' | 640 | 480 | 480p |  
480p | 'Prominent', 'One+N', & 'Active Presence' | 640 | 480 | 1200p |  
720p | 'Single' | 1280 | 720 | 1080p |  
720p | 'Equal' | 1280 | 720 | 720p |  
720p | 'Prominent', 'One+N', & 'Active Presence' | 1280 | 720 | 1080p |  
1080p | 'Single' | 1920 | 1080 | 1080p |  
1080p | 'Equal' | 1920 | 1080 | 1080p |  
1080p | 'Prominent', 'One+N', & 'Active Presence' | 1920 | 1080 | 1080p |  

For 'Equal' we get exact resolution (expected resolution) that is requested. (Whatever is set for height and width)
For 'Single', 'Prominent', 'One+N', & 'Active Presence' we always get close to 720p or more.

For 1080p, We have validation, If device doesn’t support, remote resolution will be set as 720p.


# Demo
[Kitchen Sink sample app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/)

Please watch Vidcast Demo here for a happy path on the → [Vidcast URL](https://app.vidcast.io/share/00a17ebd-9275-4971-b101-80ecc1871ca3).


# Errors

The possible errors that one could get from the APIs listed below,

| API | Error | How to fix it? |
| ------------- | ------------- | ------------- |
| **setLocalVideoTrack**  | Meeting:index#setLocalVideoTrack --> Local video quality of "${localQualityLevel}" not supported, downscaling to highest possible resolution of "${height}p" | If the device doesn’t support it, remote resolution will be set to 720p. |
| **setRemoteVideoConstraints**  | setRemoteVideoConstraints: unable to set max framesize, value for level "${level}" is not defined | Need to set the defined frame size values. |


