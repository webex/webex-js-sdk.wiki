* [Introduction](#introduction)
* [Instantiating the CallSettingsClient](#instantiating-the-callsettingsclient)
* [Public APIs](#public-apis)
  * [CallSettingResponse](#callSettingResponse)
  * [Do no Disturb(DND)](#do-not-disturb-dnd)
     * [Fetch DND status](#fetch-dnd-status)
     * [ToggleSetting](#togglesetting)
     * [Set DND status](#set-dnd-status)
  * [CallForwarding](#call-forwarding)
     * [Get call forwarding settings](#get-call-forwarding-settings)
     * [Get call forward always settings](#get-call-forward-always-settings)
     * [CallForwardAlwaysSetting](#callforwardalwayssetting)
     * [Set call forwarding settings](#set-call-forwarding-settings) 
     * [CallForwardSettting](#callforwardsetting)
  * [Voicemail](#voicemail)
     * [Fetch voicemail settings](#fetch-voicemail-settings)
     * [Set voicemail settings](#set-voicemail-settings)
     * [VoicemailSetting](#voicemailsetting)
  * [Call Waiting](#call-waiting)
     * [Get call waiting settings](#get-call-waiting-settings)

# Introduction

This document helps in understanding the various call settings that are available in the Calling SDK. Calling SDK consists of various modules which are created at the time of its initialization, CallSettingsClient is one of these modules. Refer to the [Getting Started documentation](https://github.com/webex/webex-js-sdk/wiki/Quickstart-Guide-(Calling)) to understand how calling instance is created and different modules are instantiated. 

CallSettingsClient allows to fetch and update user-specific settings for the following features:

1.  Do not disturb (DND)
2.  Call Forwarding
3.  Voicemail
4.  Call waiting

## Instantiating the CallSettingsClient

```js
const callSettings = calling.callSettingsClient
```

Public APIs
-----------

Developers have the option to select from multiple backends when working with the CallingSDK, including UCM, Broadworks, and WXCalling. These backends share similar APIs and implementation methodologies, ensuring a consistent development experience. However, it's important to be aware that certain APIs are specific to particular backends, such as "getCallForwardAlways," which is exclusive to the UCM backend. 

### CallSettingResponse

All APIs within the callSettingsClient return a standardized response type known as the "CallSettingResponse". This response type encompasses three key components: the status code, data, and message. The "data" component of this response object serves as a container for either the "callSettings" object or the "error" object, depending on whether the API call was successful or encountered an issue.

The "callSettings" object, present in the "data" field, contains a variety of data types, each specific to the API invoked. These data types are as follows:

*   [ToggleSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#toggleSetting)
*   [CallForwardSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#callForwardSetting)
*   [VoicemailSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#voicemailSetting)
*   [CallForwardAlwaysSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#callForwardAlwaysSetting)

  

**CallSettingResponse**

```js
{
  statusCode: number;
  data: {
    callSetting?: ToggleSetting | CallForwardSetting | VoicemailSetting | CallForwardAlwaysSetting;
    error?: string;
  };
  message: string | null;
};
```

### Do not disturb (DND)

DND feature allows users to temporarily disable notifications or incoming communication on their devices. This feature comprises two available APIs: getDoNotDisturbSetting() and setDoNotDisturbSetting(), each of which is elaborated upon in the following sections.

#### Fetch DND status

This API serves the purpose of retrieving the Do Not Disturb (DND) setting for a user. By default, DND is disabled for users. However, should a user choose to modify their DND setting, this API will provide the updated value, allowing developers to access the current status of DND for the user.  The API returns the [ToggleSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#toggleSetting)

  

object in the callSetting object of the response.  

```js
const response = await callSettings.getDoNotDisturbSetting();
```

<table class="relative-table wrapped confluenceTable" style="width: 32.533%;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">&nbsp;&nbsp; --</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

#### ToggleSetting

When the API response is successful, it includes a specific data structure called "ToggleSetting" within the "callSettings" object. The "ToggleSetting" object contains various attributes that provide information related to the Do Not Disturb (DND) setting.

The following table covers the attributes present in the ToggleSetting object.

<table class="relative-table wrapped confluenceTable"><colgroup><col style="width: 21.7167%;"><col style="width: 57.4905%;"><col style="width: 8.06618%;"><col style="width: 12.7198%;"></colgroup><tbody><tr><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Name</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Description</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Type</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Required</strong></td></tr><tr><td class="confluenceTd">enabled</td><td class="confluenceTd"><code>true</code> if the Do Not Disturb feature is enabled.</td><td class="confluenceTd"><p><em><strong>Boolean</strong></em></p></td><td class="confluenceTd"><p>Yes</p></td></tr><tr><td class="confluenceTd">ringSplashEnabled</td><td class="confluenceTd">Enables a Ring Reminder to play a brief tone on your desktop phone when you receive incoming calls.</td><td class="confluenceTd"><p><em><strong>Boolean</strong></em></p></td><td class="confluenceTd">Yes</td></tr></tbody></table>

  

 An example of the response for `getDoNotDisturbSetting()` API successful retrieval of the DND settings.

```js
{
    "statusCode": 200,
    "data": {
        "callSetting": {
            "enabled": false,
            "ringSplashEnabled": false
        }
    },
    "message": "SUCCESS"
}
```

#### Set DND status

This API serves the purpose of configuring the Do Not Disturb (DND) status for a user. Through this API, users can adjust their DND status as needed. It accepts a boolean parameter: when set to "true," it activates DND, and when set to "false," it deactivates DND for the user. 

```java
const response = await callSettings.setDoNotDisturbSetting(true);
```

  

<table class="relative-table wrapped confluenceTable" style="width: 32.533%;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">Boolean</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

If the API is successful, the API returns the new [ToggleSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#toggleSetting)  

object in the callSetting object of the response. An example of the response for set`DoNotDisturbSetting(flag) API`.  

```js
{
    "statusCode": 204,
    "data": {
        "callSetting": {
            "enabled": false,
            "ringSplashEnabled": false
        }
    },
    "message": "SUCCESS"
}
```

### Call Forwarding

Call forwarding feature that allows users to redirect incoming calls to a different phone number or extension, ensuring they never miss important calls. This feature comprises two available APIs:getCallForwardSetting() and setCallForwardSetting(), each of which is elaborated upon in the following sections.

#### Get call forwarding settings

 This API facilitates the retrieval of call-forwarding settings for a user. Within the Calling SDK, developers have the flexibility to configure call forwarding preferences, including settings for scenarios such as when the user is engaged in another call, when an incoming call remains unanswered, and even when the user wishes to forward all incoming calls.

In the event of a successful API call, the response includes the [CallForwardSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#callForwardSetting) in the callSetting object.  

```js
const response = await callSettings.getCallForwardSetting()
```

<table class="relative-table wrapped confluenceTable"><colgroup><col style="width: 22.3721%;"><col style="width: 77.6556%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">&nbsp;&nbsp; --</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="[#id-[DRAFT]WebSDKWiki|CallSettings-](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#)callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

An example of the response for getCallForwardSetting`()` API successful retrieval of the call forwarding settings is given below.

```js
{
  "statusCode": 200,
  "data": {
    "callSetting": {
      "callForwarding": {
        "always": {
          "enabled": false,
          "ringReminderEnabled": false,
          "destinationVoicemailEnabled": false
        },
        "busy": {
          "enabled": false,
          "destinationVoicemailEnabled": false
        },
        "noAnswer": {
          "enabled": false,
          "numberOfRings": 3,
          "systemMaxNumberOfRings": 20,
          "destinationVoicemailEnabled": false
        }
      },
      "businessContinuity": {
        "enabled": false,
        "destinationVoicemailEnabled": false
      }
    }
  },
  "message": "SUCCESS"
}

```

#### Get call forward always settings

The Call Forwarding Always feature allows users to ensure that all incoming calls, regardless of their current status or availability, are automatically redirected to a designated destination. This API is designed for fetching the call forwarding always setting, with an added functionality to verify the call forwarding always setting for voicemail. In cases where call forwarding is configured to a specific destination, that destination takes precedence.

The API accepts a directory number for which you wish to retrieve the settings. Upon a successful API call, the response will include the [CallForwardAlwaysSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#callForwardAlwaysSetting) in the callSetting object.

```js
const directoryNumber = '123456789'
const response = await callSettings.getCallForwardAlwaysSetting(directoryNumber);
```

<table class="relative-table wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">&nbsp;string</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="[#id-[DRAFT]WebSDKWiki|CallSettings-](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#)callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

#### CallForwardAlwaysSetting

GetCallForwardAlwaysSetting returns CallForwardAlwaysSetting object in callSetting object. The following table covers the attributes in the CallForwardAlwaysSetting object. Followed by the example code block.

<table class="relative-table wrapped confluenceTable"><colgroup><col><col style="width: 21.7167%;"><col style="width: 57.4905%;"><col style="width: 8.06618%;"><col style="width: 12.7198%;"></colgroup><tbody><tr><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey">S.no</td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Name</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Description</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Type</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Required</strong></td></tr><tr><td colspan="1" class="confluenceTd">1.</td><td class="confluenceTd">enabled</td><td class="confluenceTd">'Always' call forwarding is enabled/disabled</td><td class="confluenceTd"><p><em><strong>Object</strong></em></p></td><td class="confluenceTd"><p>Yes</p></td></tr><tr><td colspan="1" class="confluenceTd">2.</td><td class="confluenceTd">ringReminderEnabled</td><td class="confluenceTd">If <code>true</code>, a brief tone will be played on the person's phone when a call has been forwarded.</td><td class="confluenceTd"><p><em><strong>Boolean</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">3.</td><td class="confluenceTd">destinationVoicemailEnabled</td><td class="confluenceTd">Indicates the enabled or disabled state of sending incoming calls to voicemail when the destination is an internal phone number and that number has the voicemail service enabled.</td><td class="confluenceTd"><p><em><strong>Boolean<br></strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">4.</td><td class="confluenceTd">destination</td><td class="confluenceTd">Destination for 'always' call forwarding</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">No</td></tr></tbody></table>

```js
{
  statusCode: 204,
  data: {
    callSetting: {
      callForwarding: {
        enabled: false,
        destination: '',
        ringReminderEnabled: false,
        destinationVoicemailEnabled: false,
      },
    },
  },
  message: 'SUCCESS',
};
```

#### Set call forwarding settings

This API serves the purpose of configuring call forwarding settings for a specific user. Upon successful execution, it will provide the CallForwardSetting within the callSetting object. The CallForwardSetting comprises individual objects for three scenarios: busy, no answer, and always. Developers can utilize this object to indicate their preferences for call forwarding in these specific situations. Additionally, the API supports business continuity by enabling users to forward calls even when they are not currently connected to any network.

```js
const response = await callSettings.setCallForwardSetting(callForwardingSettings);
```

  

<table class="relative-table wrapped confluenceTable"><colgroup><col style="width: 22.3721%;"><col style="width: 77.6556%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">&nbsp;<span class="inline-comment-marker" data-ref="fce624a1-8767-4524-a551-9e82d7baec55"><a href="#id-[DRAFT]WebSDKWiki|CallSettings-callForwardSetting">CallForwardSetting</a></span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="[#id-[DRAFT]WebSDKWiki|CallSettings-](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#)callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

#### CallForwardSetting

SetCallForwarding accepts a CallForwardSetting object. The following table covers the attributes in the CallForwardSetting object.

<table class="relative-table wrapped confluenceTable" style="width: 75.566%;"><colgroup><col><col style="width: 21.7167%;"><col style="width: 57.4905%;"><col style="width: 8.06618%;"><col style="width: 12.7198%;"></colgroup><tbody><tr><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey">S.no</td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey" title="Background color : "><strong>Name</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey" title="Background color : "><strong>Description</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey" title="Background color : "><strong>Type</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey" title="Background color : "><strong>Required</strong></td></tr><tr><td colspan="1" class="confluenceTd">1.</td><td class="confluenceTd"><span class="inline-comment-marker" data-ref="51cc1fb3-e62f-4e81-b047-f39c0a28991a">callForwarding</span></td><td class="confluenceTd">Settings related to "Always", "Busy", and "No Answer" call forwarding.</td><td class="confluenceTd"><p><em><strong>Object</strong></em></p></td><td class="confluenceTd"><p>Yes</p></td></tr><tr><td colspan="1" class="confluenceTd">1.1</td><td class="confluenceTd"><span class="inline-comment-marker" data-ref="deabf274-edd1-4cea-935a-b887c59d8029">always</span></td><td class="confluenceTd">Settings for forwarding all incoming calls</td><td class="confluenceTd"><p><em><strong>Object</strong></em></p></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">1.1.a</td><td class="confluenceTd">enabled</td><td class="confluenceTd">'always' call forwarding is enabled/disabled</td><td class="confluenceTd"><p><em><strong>Boolean<br></strong></em></p></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">1.1.b</td><td class="confluenceTd">destination</td><td class="confluenceTd">Destination for 'always' call forwarding</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.1.c</td><td class="confluenceTd">&nbsp;ringReminderEnabled</td><td class="confluenceTd"><p>If <code>true</code>, a brief tone will be played on the person's phone when a call has been forwarded.</p></td><td class="confluenceTd"><p><em><strong>Boolean</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.1.d</td><td colspan="1" class="confluenceTd">destinationVoicemailEnabled</td><td colspan="1" class="confluenceTd">Indicates the enabled or disabled state of sending incoming calls to voicemail when the destination is an internal phone number and that number has the voicemail service enabled.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.2</td><td colspan="1" class="confluenceTd">busy</td><td colspan="1" class="confluenceTd">Setting for forwarding incoming calls when a person is busy</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">1.2.a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">'busy' call forwarding enabled/disabled</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">1.2.b</td><td colspan="1" class="confluenceTd">destination</td><td colspan="1" class="confluenceTd">Destination for 'busy' call forwarding</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd"><p>No</p></td></tr><tr><td colspan="1" class="confluenceTd">1.2.c</td><td colspan="1" class="confluenceTd">destinationVoicemailEnabled</td><td colspan="1" class="confluenceTd">Indicates the enabled or disabled state of sending incoming calls to voicemail when the destination is an internal phone number and that number has the voicemail service enabled.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.3</td><td colspan="1" class="confluenceTd">noAnswer</td><td colspan="1" class="confluenceTd">Settings for forwarding when the call is not answered</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">1.3.a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">'noAnswer' call forwarding enabled/disabled</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">1.3.b</td><td colspan="1" class="confluenceTd">destination</td><td colspan="1" class="confluenceTd">Destination for 'noAnswer' call forwarding</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.3.c</td><td colspan="1" class="confluenceTd">numberOfRings</td><td colspan="1" class="confluenceTd">The number of rings before the call will be forwarded if unanswered.</td><td colspan="1" class="confluenceTd"><em><strong>number</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.3.d</td><td colspan="1" class="confluenceTd">systemMaxNumberOfRings</td><td colspan="1" class="confluenceTd">System-wide maximum number of rings allowed for <code>numberOfRings</code> setting.</td><td colspan="1" class="confluenceTd"><em><strong>number</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">1.3.e</td><td colspan="1" class="confluenceTd">destinationVoicemailEnabled</td><td colspan="1" class="confluenceTd">Indicates the enabled or disabled state of sending incoming calls to voicemail when the destination is an internal phone number and that number has the voicemail service enabled.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">2.</td><td colspan="1" class="confluenceTd">businessContinuity</td><td colspan="1" class="confluenceTd">Settings for sending calls to a destination of your choice if your phone is not connected to the network.</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">2.1</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">Business Continuity is enabled or disabled.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">2.2</td><td colspan="1" class="confluenceTd">destination</td><td colspan="1" class="confluenceTd">Destination for Business Continuity.</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">2.3</td><td colspan="1" class="confluenceTd">destinationVoicemailEnabled</td><td colspan="1" class="confluenceTd"><p>Indicates the enabled or disabled state of sending incoming calls to the destination number's voicemail if the destination is an internal phone number and that number has the voicemail service enabled.</p></td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr></tbody></table>

An example of a CallForwardSetting object is given below

```js
const callForwardingSettings = {
  callForwarding: {
    always: {
      enabled: false,
    },
    busy: {
      enabled: false,
    },
    noAnswer: {
      enabled: true,
      destination: '123123',
      numberOfRings: 3,
    },
  },
  businessContinuity: {
    enabled: true,
	destination: '321321',
 	destinationVoicemailEnabled: false
  },
}
```

An example of the response for `setCallForwardingSetting``(callForwardingSettings)` api.

```js
{
  "statusCode": 204,
  "data": {
    "callSetting": {
      "callForwarding": {
        "always": {
          "enabled": false,
          "destination": "",
          "ringReminderEnabled": false,
          "destinationVoicemailEnabled": false
        },
        "busy": {
          "enabled": true,
          "destination": "9075551333",
          "destinationVoicemailEnabled": true
        },
        "noAnswer": {
          "enabled": false,
          "destination": "",
          "numberOfRings": 2,
          "systemMaxNumberOfRings": 20,
          "destinationVoicemailEnabled": false
        }
      },
      "businessContinuity": {
        "enabled": false,
        "destination": "",
        "destinationVoicemailEnabled": false
      }
    }
  },
  "message": "SUCCESS"
}

```

### Voicemail

#### Fetch voicemail settings

This API is used to retrieve the voicemail configuration settings for a user. In the event of a successful API call, it will provide the [VoicemailSetting](https://github.com/webex/webex-js-sdk/wiki/Calling-Call-Settings#voicemailSetting) within the callSetting object.  

```js
const response = await callSettings.getVoicemailSetting(); 
```

<table class="relative-table wrapped confluenceTable" style="width: 32.533%;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">&nbsp;&nbsp; --</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="#id-[DRAFT]WebSDKWiki|CallSettings-callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

An example of the response for getVoicemailSetting`()` API successful retrieval of the voicemail settings.

```js
{
    "statusCode": 200,
    "data": {
        "callSetting": {
            "enabled": true,
            "sendAllCalls": {
                "enabled": false
            },
            "sendBusyCalls": {
                "enabled": true,
                "greeting": "DEFAULT",
                "greetingUploaded": false
            },
            "sendUnansweredCalls": {
                "enabled": true,
                "greeting": "DEFAULT",
                "greetingUploaded": false,
                "numberOfRings": 3,
                "systemMaxNumberOfRings": 20
            },
            "notifications": {
                "enabled": false
            },
            "transferToNumber": {
                "enabled": false
            },
            "emailCopyOfMessage": {
                "enabled": false
            },
            "messageStorage": {
                "mwiEnabled": true,
                "storageType": "INTERNAL",
                "externalEmail": "atlas.test.wxcwebrtc.user50+client5@gmail.com"
            },
            "faxMessage": {
                "enabled": false
            },
            "voiceMessageForwardingEnabled": true
        }
    },
    "message": "SUCCESS"
}
```

#### Set voicemail settings

Developers can utilize this API to allow users to make choices regarding call handling: they can opt to route callers to voicemail when the user is occupied, when a call goes unanswered, or choose to direct all incoming calls to voicemail. If the API is successful it returns the [VoicemailSetting](#id-[DRAFT]WebSDKWiki|CallSettings-voicemailSetting) in the callSetting object.

```js
const response = await callSettings.setVoicemailSetting(voicemailSetting);
```

  

<table class="relative-table wrapped confluenceTable" style="width: 32.533%;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><a href="#id-[DRAFT]WebSDKWiki|CallSettings-voicemailSetting">VoicemailSetting</a></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd"><span class="inline-comment-marker" data-ref="3f48b933-5344-4f74-a114-71299ddad81d">Promise&lt;<a href="#id-[DRAFT]WebSDKWiki|CallSettings-callSettingResponse">CallSettingResponse</a>&gt;</span></td></tr></tbody></table>

#### VoicemailSetting

SetVoicemailSetting accepts a VoicemailSetting object. The following table covers the attributes in the VoicemailSetting object.

<table class="relative-table wrapped confluenceTable" style="width: 80.2498%;"><colgroup><col><col style="width: 19.5067%;"><col style="width: 54.9821%;"><col style="width: 13.2392%;"><col style="width: 12.2655%;"></colgroup><tbody><tr><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey">S.no</td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Name</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Description</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Type</strong></td><td class="highlight-grey confluenceTd" colspan="1" data-highlight-colour="grey"><strong>Required</strong></td></tr><tr><td colspan="1" class="confluenceTd">1.</td><td class="confluenceTd">enabled</td><td class="confluenceTd">Voicemail is enabled or disabled.</td><td class="confluenceTd"><p><em><strong>Boolean</strong></em></p></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">2.</td><td class="confluenceTd">sendAllCalls</td><td class="confluenceTd">Settings for sending all calls to voicemail.</td><td class="confluenceTd"><strong>Object</strong></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">2. a</td><td class="confluenceTd"><span class="inline-comment-marker" data-ref="b7286252-2dbe-425b-a05d-76634d6989e5">enabled</span></td><td class="confluenceTd">All calls will be sent to voicemail.</td><td class="confluenceTd"><em><strong>Boolean</strong></em></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">3.</td><td class="confluenceTd">sendBusyCalls</td><td class="confluenceTd">Settings for sending calls to voicemail when the line is busy.</td><td class="confluenceTd"><em><strong>Object</strong></em></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">3. a</td><td class="confluenceTd">enabled</td><td class="confluenceTd">Calls will be sent to voicemail when busy.</td><td class="confluenceTd"><em><strong>Boolean</strong></em></td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">3. b</td><td colspan="1" class="confluenceTd">&nbsp;greeting</td><td colspan="1" class="confluenceTd">Type of greeting to be played, 'default' or 'custom'</td><td colspan="1" class="confluenceTd"><p><em><strong>string</strong></em></p></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">3. c</td><td colspan="1" class="confluenceTd">greetingUploaded</td><td colspan="1" class="confluenceTd">True if a custom greeting is uploaded</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">4.</td><td colspan="1" class="confluenceTd">sendUnansweredCalls</td><td colspan="1" class="confluenceTd">Settings for sending calls to voicemail when the line is busy.</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">4. a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">Unanswered call sent to voicemail is enabled or disabled.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">4. b</td><td colspan="1" class="confluenceTd">greeting</td><td colspan="1" class="confluenceTd">Type of greeting to be played, 'default' or 'custom'</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">4. c</td><td colspan="1" class="confluenceTd">greetingUploaded</td><td colspan="1" class="confluenceTd">True if a custom greeting is uploaded</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">4. d</td><td colspan="1" class="confluenceTd">numberOfRings</td><td colspan="1" class="confluenceTd">The number of rings before an unanswered call will be sent to voicemail.</td><td colspan="1" class="confluenceTd"><em><strong>number</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">4. e</td><td colspan="1" class="confluenceTd">systemMaxNumberOfRings</td><td colspan="1" class="confluenceTd">System-wide maximum number of rings allowed for <code>numberOfRings</code> setting</td><td colspan="1" class="confluenceTd"><em><strong>number</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">5.</td><td colspan="1" class="confluenceTd">notifications</td><td colspan="1" class="confluenceTd">Settings for notifications when there are any new voicemails.</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">5. a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">Notifications for voicemails will be sent.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">5. b</td><td colspan="1" class="confluenceTd">destination</td><td colspan="1" class="confluenceTd">Email address to which the notification will be sent.</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">6.</td><td colspan="1" class="confluenceTd">transferToNumber</td><td colspan="1" class="confluenceTd">Settings for voicemail caller to transfer to a different number by pressing zero (0).</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">6. a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">Enable or disable voicemail caller transfer to a destination by pressing zero (0).</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">6. b</td><td colspan="1" class="confluenceTd">destination</td><td colspan="1" class="confluenceTd">The number voicemail caller will be transferred to when they press zero (0).</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">7.</td><td colspan="1" class="confluenceTd">emailCopyOfMessage</td><td colspan="1" class="confluenceTd">Settings for sending a copy of new voicemail message audio via email.</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">7. a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">When <code>true</code> copy of the new voicemail message audio will be sent to the designated email.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">7. b</td><td colspan="1" class="confluenceTd">emailId</td><td colspan="1" class="confluenceTd">Email address to which the new voicemail audio will be sent.</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">8.</td><td colspan="1" class="confluenceTd">messageStorage</td><td colspan="1" class="confluenceTd">Settings for storage for new voicemails</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">8. a</td><td colspan="1" class="confluenceTd">mwiEnabled</td><td colspan="1" class="confluenceTd">When <code>true</code> desktop phone will indicate there are new voicemails.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">8. b</td><td colspan="1" class="confluenceTd">storageType</td><td colspan="1" class="confluenceTd">Designates which type of voicemail message storage is used, 'internal' or 'external'</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">8. c</td><td colspan="1" class="confluenceTd">externalEmail</td><td colspan="1" class="confluenceTd">External email address to which the new voicemail audio will be sent.</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">9.</td><td colspan="1" class="confluenceTd">faxMessage</td><td colspan="1" class="confluenceTd">Settings for fax messages for new voicemails</td><td colspan="1" class="confluenceTd"><em><strong>Object</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">9. a</td><td colspan="1" class="confluenceTd">enabled</td><td colspan="1" class="confluenceTd">When <code>true</code> fax messages for new voicemails will be sent to the designated number.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">9. b</td><td colspan="1" class="confluenceTd">phoneNumber</td><td colspan="1" class="confluenceTd">Designates phone number for fax.</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">9. c</td><td colspan="1" class="confluenceTd">extension</td><td colspan="1" class="confluenceTd">Designates optional extension for fax.</td><td colspan="1" class="confluenceTd"><em><strong>string</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">10.</td><td colspan="1" class="confluenceTd">voiceMessageForwardingEnabled</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr></tbody></table>

```js
const voicemailSetting = {
      enabled: true,
      sendAllCalls: {
        enabled: false,
      },
      sendBusyCalls: {
        enabled: true,
      },
      sendUnansweredCalls: {
        enabled: true,
        numberOfRings: 3,
      },
      notifications: {
        enabled: true,
        destination: dummyEmail,
      },
      emailCopyOfMessage: {
        enabled: true,
        emailId: dummyEmail,
      },
      messageStorage: {
        mwiEnabled: true,
        storageType: 'INTERNAL',
        externalEmail: dummyEmail,
      },
      voiceMessageForwardingEnabled: false,
    };


const response = await callSettingsClient.setVoicemailSetting(voicemailSetting);
```

An example of the successful response for setVoicemailSetting`()` API is given below.

```js
{
    "statusCode": 204,
    "data": {
        "callSetting": {
            "enabled": true,
            "sendAllCalls": {
                "enabled": false
            },
            "sendBusyCalls": {
                "enabled": true
            },
            "sendUnansweredCalls": {
                "enabled": false
            },
            "notifications": {
                "enabled": false
            },
            "emailCopyOfMessage": {
                "enabled": false
            },
            "messageStorage": {
                "mwiEnabled": true
            }
        }
    },
    "message": "SUCCESS"
}
```

### Call Waiting

#### Get call waiting settings

Call waiting is a feature that allows a user to receive incoming calls while they are already on an active call. When call waiting is enabled, the user is notified of an incoming call and given the option to put the current call on hold temporarily to answer the new call. This API is used to get the call waiting settings for a user.

```js
const response = await callSettings.getCallWaitingSetting();
```

<table class="relative-table wrapped confluenceTable" style="width: 32.533%;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">&nbsp;&nbsp; --</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td class="confluenceTd">Promise&lt;<a href="#id-[DRAFT]WebSDKWiki|CallSettings-callSettingResponse">CallSettingResponse</a>&gt;</td></tr></tbody></table>

An example of the response for getCallWaitingSetting`()` API successful retrieval of the call waiting settings.

```js
{
    "statusCode": 200,
    "data": {
        "callSetting": {
            "enabled": true
        }
    },
    "message": "SUCCESS"
}
```