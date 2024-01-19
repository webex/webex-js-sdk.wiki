* [Introduction](#Introduction)
* [Streams](#Streams)
* [Effects](#Effects)
  * [Virtual Background Effect](#Virtual-Background-Effect)
    * [Applying the virtual background effect](#Applying-the-virtual-background-effect)
  * [Noise Reduction Effect](#Noise-Reduction-Effect)
    * [Microphone stream and noise reduction effect](#Microphone-stream-and-noise-reduction-effect)
*   [Helper Methods for Effects](#Helper-Methods-for-Effects)

# Introduction

Meetings SDK 3.0 introduces new APIs designed to facilitate the management of local media streams for audio, video, and screen sharing. This document explains how Streams function with two newly added effects: **VirtualBackgroundEffect** and **NoiseReductionEffect**. These effects and corresponding methods are available in the plugin-meetings package. Developers can explore and play around with these effects in the Kitchen sink app [here](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings).

# Streams

## Introduction

The classes that have been introduced are below.

1.  **[LocalCameraStream](https://github.com/webex/webrtc-core/blob/main/src/media/local-camera-stream.ts)**
2.  **[LocalMicrophone](https://github.com/webex/webrtc-core/blob/main/src/media/local-microphone-track.ts#L6)[Stream](https://github.com/webex/webrtc-core/blob/main/src/media/local-microphone-stream.ts)**
3.  **[LocalDisplay](https://github.com/webex/webrtc-core/blob/main/src/media/local-display-track.ts#L11)[Stream](https://github.com/webex/webrtc-core/blob/main/src/media/local-display-stream.ts)**
4.  **[LocalSystemAudioStream](https://github.com/webex/webrtc-core/blob/main/src/media/local-system-audio-stream.ts)**

Use these methods to create Streams for various devices.
1.  **createCameraStream**
2.  **createMicrophoneStream**
3.  **createDisplayStream**
4.  **createDisplayStreamWithAudio**

Import Streams into your applications via plugin-meetings package as shown in the code snippet below.

```js
import { 
  LocalCameraStream,
  LocalMicrophoneStream,
  LocalDisplayStream,
  LocalSystemAudioStream,
  createCameraStream,
  createMicrophoneStream,
  createDisplayStream,
  createDisplayStreamWithAudio
 } from '@webex/plugin-meetings';
```

## Create Streams

To create any of the mentioned local streams (camera, microphone, or display), simply invoke the respective method while optionally passing the required parameters as shown below.

```js
const cameraStream = await createCameraStream(cameraConstraints);

const microphoneStream = await createMicrophoneStream(audioConstraints);

const [localShareVideoStream, localShareAudioStream] = await createDisplayStreamWithAudio();
```

  
Here are the constraints that the create functions accept.

```js
const cameraConstraints = {
    deviceId?: ConstrainDOMString;
    width?: ConstrainULong;
    height?: ConstrainULong;
    aspectRatio?: ConstrainDouble;
    frameRate?: ConstrainDouble;
    facingMode?: ConstrainDOMString;
};

const audioConstraints = {
    deviceId?: string;
    autoGainControl?: boolean;
    echoCancellation?: boolean;
    noiseSuppression?: boolean;
};
```

# Effects

Meetings 3.0 SDK introduces two media effects:

1.  **VirtualBackgroundEffect**
2.  **NoiseReductionEffect**

## Virtual Background Effect

The virtual background can take the form of an image, an MP4 video, or the user's background with applied blur. The blur option offers flexibility with adjustable strength and quality levels, with higher settings demanding greater computational resources.

We have following API to create the effect. Access this API via the **meetings** object as mentioned below:

```js
await webex.meetings.createVirtualBackgroundEffect(options);
```
 

<table class="relative-table wrapped confluenceTable" style="width: 79.9539%;"><colgroup><col style="width: 11.5439%;"><col style="width: 88.506%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><span style="color: rgb(0,0,0);"><strong>Asynchronous</strong></span></td><td style="text-align: left;" class="confluenceTd"><span style="color: rgb(0,0,0);">Yes</span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><span style="color: rgb(0,0,0);"><strong>Parameters</strong></span></td><td style="text-align: left;" class="confluenceTd"><p class="auto-cursor-target"><span style="color: rgb(0,0,0);">options</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Name</span></th><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Description</span></th><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Values</span></th><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Required</span></th></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">generator</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Determines where the model runs (on main thread or background thread)</span></td><td class="confluenceTd"><p class="auto-cursor-target"><span style="color: rgb(0,0,0);">string</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>local</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>worker</code></span></td></tr></tbody></table></div></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Optional, Defaults to&nbsp;<code>worker</code></span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">frameRate</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Determines how many frames are sent to the model per second</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);"><code>number</code></span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">0-60</span></td></tr></tbody></table></div></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Optional, Defaults to&nbsp;<code>30</code></span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">quality</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Determines the accuracy of the model (higher accuracy requires additional CPU resources)</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">string</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>LOW</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>MEDIUM</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>HIGH</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>ULTRA</code></span></td></tr></tbody></table></div></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Optional, Defaults to&nbsp;<code>LOW</code></span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">mirror</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Whether the output image should be flipped horizontally</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">boolean</span></p></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Optional, Defaults to&nbsp;<code>false</code></span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">mode</span></td><td class="confluenceTd"><span class="inline-comment-marker" data-ref="123ba087-96a8-4d86-82a6-b83833899b4b">Determines the kind of background to render behind the user</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">string</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>BLUR</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>IMAGE</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>VIDEO</code></span></td></tr></tbody></table></div></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Optional, Defaults to&nbsp;<code>BLUR</code></span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">blurStrength</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">How strongly the background should be blurred</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">string</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>WEAK</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>MODERATE</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>STRONG</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>STRONGER</code></span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><code>STRONGEST</code></span></td></tr></tbody></table></div></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Required in&nbsp;<code>BLUR</code>&nbsp;mode</span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">bgImageUrl</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Path to the background image to replace the original background</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">string</span></p><p><span style="color: rgb(0,0,0);">Fully qualified URL</span></p></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Required in&nbsp;<code>IMAGE</code>&nbsp;mode</span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">bgVideoUrl</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Path to the background video to replace the original background</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">string</span></p><p><span style="color: rgb(0,0,0);">Fully qualified URL (mp4 only)</span></p></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Required in&nbsp;<code>VIDEO</code>&nbsp;mode</span></td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><span style="color: rgb(0,0,0);"><strong>Returns</strong></span></td><td colspan="1" style="text-align: left;" class="confluenceTd"><span style="color: rgb(0,0,0);">A promise that returns virtual background effect</span></td></tr></tbody></table>

### Applying the Virtual Background Effect

Follow these steps to apply the virtual background effect to your camera stream.

1. Let's create a local camera stream, which we'll later apply the blur background effect to.
    
    ```js
    const cameraConstraints = { width: 640, height: 480 };
    
    const cameraStream = await createCameraStream(cameraConstraints);
    ```
    
2.  Add the camera stream on your video srcObject in your code
    
    ```js
    meetingStreamsLocalVideo.srcObject = cameraStream.outputStream
    ```
    
3.  Then, create the virtual background effect using createVirtualBackgroundEffect()
    
    ```js
    const effect = await webex.meetings.createVirtualBackgroundEffect();   //we're not passing any optional parameters as default mode is BLUR
    ```
    
4.  After creating the blur background effect, we will utilize the addEffect method of the local camera stream to apply the newly created effect to the camera stream.
    
    ```js
    const effect = await cameraStream.addEffect("blur-background", effect);
    ```
    
5.  Now that we've added the effect to the camera stream, we need to enable the effect to observe it in action on the video. 
    
    ```js
    await effect.enable();
    ```
    
6.  You will now be able to observe the virtual background effect applied to your camera stream.
    

## Noise Reduction Effect

The noise reduction effect is designed to eliminate background noise from an audio stream, ensuring clear audio during calls. To create this effect, you can access the following API through the meetings object, as shown below.

```js
await webex.meetings.createNoiseReductionEffect(options);
```

  

<table class="relative-table wrapped confluenceTable" style="width: 66.7435%;"><colgroup><col style="width: 13.8321%;"><col style="width: 86.2212%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><span style="color: rgb(0,0,0);"><strong>Asynchronous</strong></span></td><td style="text-align: left;" class="confluenceTd"><span style="color: rgb(0,0,0);">Yes</span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7" style="text-align: left;"><span style="color: rgb(0,0,0);"><strong>Parameters</strong></span></td><td style="text-align: left;" class="confluenceTd"><p class="auto-cursor-target"><span style="color: rgb(0,0,0);">options</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Name</span></th><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Description</span></th><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Values</span></th><th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Required</span></th></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">audioContext</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);"><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">An optional</span><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">&nbsp;</span><code><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">AudioContext</span></code><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">&nbsp;</span><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">for custom behaviour, for </span><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">e.g.,<br><br></span></span></p><p><span class="inline-comment-marker" data-ref="7ae06cc5-b9b2-48ef-accf-4dfd61103708">const audioContext = new AudioContext({sampleRate: 48000});</span></p></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">object</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">No</span></td></tr><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">mode</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">Determines whether to run in&nbsp;<code>WORKLET</code>&nbsp;mode or&nbsp;<code>LEGACY</code>&nbsp;mode for older browsers</span></td><td class="confluenceTd"><p><span style="color: rgb(0,0,0);">string</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><span style="color: rgb(0,0,0);">WORKLET</span></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">LEGACY</span></td></tr></tbody></table></div></td><td class="confluenceTd"><span style="color: rgb(0,0,0);">No, Defaults to&nbsp;<code>WORKLET</code></span></td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7" style="text-align: left;"><span style="color: rgb(0,0,0);"><strong>Returns</strong></span></td><td colspan="1" style="text-align: left;" class="confluenceTd"><span style="color: rgb(0,0,0);">A promise that returns noise reduction effect</span></td></tr></tbody></table>

### Applying the Noise Reduction Effect

Follow these steps to apply the noise reduction effect on a microphone stream.

```js
const microphoneStream = await createMicrophoneStream();

const effect = await webex.meetings.createNoiseReductionEffect();
               
meetingStreamsLocalAudio.srcObject = microphoneStream.outputStream;

const effect = await microphoneStream.addEffect("noise-reduction", effect);

await effect.enable();

```

## Helper Methods for Effects

Both effects offer generic helper methods for various purposes.

*   effect.**disable()** - disables the effect
*   effect.**dispose()** - tears down the effect
*   effect.**setEnabled(**enable**)** \- single method to enable or disable the effect    // pass true to enable the effect and false for disable
*   stream.**getEffectByName('**effectName**')** \- get the effect added on the stream
*   stream.**getAllEffects(****)** \- get all the effects added on the stream
*   stream.**disposeEffects()** \- tears down all the effects from the stream
