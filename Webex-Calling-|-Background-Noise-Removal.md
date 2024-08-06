> [!Caution]
> ### This documentation may no longer be current. Click [here](https://developer.webex.com/docs/sdks/webex-calling-sdk-web-background-noise-reduction) to view the updated content on our Developer Portal.


> ### Table of Contents
>
> *   [Introduction](#introduction)
> *   [Prerequisites](#prerequisites)
> *   [Setting up the BNR](#setting-up-the-bnr)
>     *   [Step 1: Obtaining the LocalAudioStream](#step-1-obtaining-the-localaudiostream)
>     *   [Step 2: Creating & Adding Noise Removal Effect](#step-2-creating--adding-noise-removal-effect)
>         *   [Creating an effect](#creating-an-effect)
>         *   [Adding the effect](#adding-the-effect)
> *   [Enabling Background Noise Removal](#enabling-background-noise-removal)
> *   [Disabling Background Noise Removal](#disabling-background-noise-removal)

Introduction
============

This document states how one can enable Background Noise Removal (BNR) on their Webex Calling calls while using the Webex Web SDK. 

Prerequisites
=============

To set up BNR for your Webex calls using the Web SDK,

1. The `webex` version should be `3.0.0` or higher.
2. For `@webex/calling` directly being consumed, the version should be `3.0.1` or higher. 
3. A valid access token from Webex.

Setting up the BNR
==================

Step 1: Obtaining the LocalAudioStream
--------------------------------------

To add the BNR effect to the Webex calls, we first need to have a `LocalAudioStream` that can be transmitted to the calls. We will obtain this `LocalAudioStream` as follows,

**Obtain LocalAudioStream**

```java
const localAudioStream = await Calling.createMicrophoneStream(constraints);
```

The `Calling` object will be available in the Global Scope once the SDK is included as CDN or can be imported as `import Calling from 'webex';`.

#### Parameters

<table class="relative-table wrapped confluenceTable" style="width: 38.0978%;"><colgroup><col style="width: 19.4129%;"><col style="width: 31.4263%;"><col style="width: 34.3839%;"><col style="width: 14.7768%;"></colgroup><tbody><tr><th class="confluenceTh">Parameter Name</th><th class="confluenceTh">Type</th><th class="confluenceTh">Description</th><th colspan="1" class="confluenceTh">Mandatory</th></tr><tr><td class="confluenceTd">constraints</td><td class="confluenceTd"><p>MediaTrackConstraints{<br><span style="color: rgb(0,0,0);">'autoGainControl',</span><br><span style="color: rgb(0,0,0);">'channelCount',</span><br><span style="color: rgb(0,0,0);">'deviceId',</span><br><span style="color: rgb(0,0,0);">'echoCancellation',</span><br><span style="color: rgb(0,0,0);">'noiseSuppression',</span><br><span style="color: rgb(0,0,0);">'sampleRate',</span><br><span style="color: rgb(0,0,0);">'sampleSize',</span><br><span style="color: rgb(0,0,0);">'suppressLocalAudioPlayback'</span><span style="color: rgb(64,63,83);"><span style="color: rgb(0,0,0);">,</span><br></span>}</p></td><td class="confluenceTd"><p>The constraints should be an object which can have any of the constraints mentioned in the <strong>Type</strong> column.</p><p>Please read about each of the supported MediaTrackConstraints here - <a class="external-link" href="https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints#instance_properties" rel="nofollow">MDN: MediaTrackConstraints</a></p></td><td colspan="1" class="confluenceTd"><span class="inline-comment-marker" data-ref="b7ab4457-4118-4873-9ed7-92e45094912c">No</span></td></tr></tbody></table>

Step 2: Creating & Adding Noise Removal Effect
----------------------------------------------

Now that we have `localAudioStream` with us, we need to create a noise removal effect and add it to the stream that we have created.

### Creating an effect

First, the effect for BNR needs to be created and it can be done as follows,

**Create BNR effect**

```java
const effect = await Calling.createNoiseReductionEffect(access_token);
```

#### Parameters

<table class="wrapped confluenceTable"><colgroup><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Parameter Name</th><th class="confluenceTh">Type</th><th colspan="1" class="confluenceTh">Description</th><th class="confluenceTh">Mandatory</th></tr><tr><td class="confluenceTd">access_token</td><td class="confluenceTd">String</td><td colspan="1" class="confluenceTd">The access token obtained from the Webex backend</td><td class="confluenceTd">Yes</td></tr></tbody></table>

### Adding the effect

Once the effect is created, it needs to be added to the `LocalAudioStream`,

**Adding the BNR effect**

Once the effect is created, add it to the `LocalAudioStream` as demonstrated below:

**Before webex `3.0.0-next.4` or @webex/calling `3.0.1-next.2`**

```js
await localAudioStream.addEffect('background-noise-removal', effect); 
```

**After webex `3.0.0-next.4` or @webex/calling `3.0.1-next.2`**

```js
await localAudioStream.addEffect(effect); 
```

#### Parameters

<table class="relative-table wrapped confluenceTable" style="width: 36.6304%;"><colgroup><col style="width: 21.8332%;"><col style="width: 8.91298%;"><col style="width: 53.8842%;"><col style="width: 15.3696%;"></colgroup><tbody><tr><th class="confluenceTh">Parameter Name</th><th class="confluenceTh">Type</th><th colspan="1" class="confluenceTh">Description</th><th class="confluenceTh">Mandatory</th></tr><tr><td class="confluenceTd">effect_name</td><td class="confluenceTd">String</td><td colspan="1" class="confluenceTd">This is simply an identifier for the created effect that can later be used while calling the <code>localAudioStream.getEffect</code> method</td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">effect</td><td colspan="1" class="confluenceTd">NoiseReductionEffect</td><td colspan="1" class="confluenceTd">The created effect obtained from the createNoiseReductionEffect API call</td><td colspan="1" class="confluenceTd">Yes</td></tr></tbody></table>

(**Note -** The Webex Web SDK supports only the '**Noise Removal**' mode)

Enabling Background Noise Removal
=================================

At this point, we will have the BNR effect added to the `LocalAudioStream`. To enable it,

*   Check if the effect is already added to the `LocalAudioStream` and enable it
*   If the effect is not added, create one with the steps mentioned above and then enable it

This can be done as follows,

  

**Enable BNR**

```java
let bnrEffect = await localAudioStream.getEffect('background-noise-removal');

if (!bnrEffect) {
    bnrEffect = await Calling.createNoiseReductionEffect(access_token);

    await localAudioStream.addEffect('background-noise-removal', bnrEffect);
}

await bnrEffect.enable();
```

(**Note -** The `enable` method does not need any parameters)

Disabling Background Noise Removal
==================================

To disable the BNR effect, one can do the following,

**Enable BNR**

```java
let bnrEffect = await localAudioStream.getEffect('background-noise-removal');

if (bnrEffect) {
    await bnrEffect.disable();
}
```

(**Note -** The `disable` method does not need any parameters)