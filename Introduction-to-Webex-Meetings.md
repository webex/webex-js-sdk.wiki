**Table of Contents**

*   [Introduction](#WebSDKWiki|IntroductiontoWebexMeetings-Introduction)
*   [The Meetings instance](#WebSDKWiki|IntroductiontoWebexMeetings-TheMeetingsinstance)
*   [How to fetch the Meetings Instance?](#WebSDKWiki|IntroductiontoWebexMeetings-HowtofetchtheMeetingsInstance?)
*   [APIs](#WebSDKWiki|IntroductiontoWebexMeetings-APIs)
    *   [Device registration for a Meeting](#WebSDKWiki|IntroductiontoWebexMeetings-DeviceregistrationforaMeeting)
    *   [Create a Meeting](#WebSDKWiki|IntroductiontoWebexMeetings-CreateaMeeting)
    *   [Get the list of all Meetings](#WebSDKWiki|IntroductiontoWebexMeetings-GetthelistofallMeetings)
    *   [Syncing the Meetings from Webex Cloud](#WebSDKWiki|IntroductiontoWebexMeetings-SyncingtheMeetingsfromWebexCloud)
    *   [Fetching Meetings by Attribute](#WebSDKWiki|IntroductiontoWebexMeetings-FetchingMeetingsbyAttribute)
    *   [Fetching PMR Information](#WebSDKWiki|IntroductiontoWebexMeetings-FetchingPMRInformation)
*   [Events](#WebSDKWiki|IntroductiontoWebexMeetings-Events)
    *   [Meetings Object is Ready](#WebSDKWiki|IntroductiontoWebexMeetings-MeetingsObjectisReady)
    *   [Meetings is registered](#WebSDKWiki|IntroductiontoWebexMeetings-Meetingsisregistered)
    *   [A meeting is added](#WebSDKWiki|IntroductiontoWebexMeetings-Ameetingisadded)
    *   [A meeting is removed](#WebSDKWiki|IntroductiontoWebexMeetings-Ameetingisremoved)
    *   [Network is disconnected](#WebSDKWiki|IntroductiontoWebexMeetings-Networkisdisconnected)
    *   [Network is connected](#WebSDKWiki|IntroductiontoWebexMeetings-Networkisconnected)

Introduction
------------

This document helps in understanding the Webex Meetings instance in the Web SDK. It explains multiple APIs related to meeting creation and fetching and related events.

The Meetings instance
---------------------

The meetings instance is part of the Webex Meetings SDK that contains a list of meetings created using the SDK and APIs to perform specific operations or listen to certain events. A detailed explanation and code examples of how to use each of them are mentioned further down this document.

How to fetch the Meetings Instance?
-----------------------------------

After [importing and initializing the Web SDK](https://github.com/webex/webex-js-sdk/wiki/Importing-and-Initializing-the-Web-SDK), the `meetings` instance will be accessible in the `webex` object as mentioned below,

```js
const webex = new Webex.init();
const meetings = webex.meetings;
```

This `meetings` constant will hold the Webex Meetings instance

APIs
----

### Device registration for a Meeting

Once we have the `meetings` instance, it can be used to register a device as follows,

```js
const webex = new Webex.init();
await webex.meetings.register();
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">No parameters required</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

### Create a Meeting

Once the registration is done, we can use the meetings instance to create a meeting as follows,

```js
const meeting = await webex.meetings.create(destination,type);
```

<table class="relative-table wrapped confluenceTable" style="letter-spacing: 0.0px;width: 54.3478%;"><colgroup><col style="width: 12.012%;"><col style="width: 87.988%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><tbody><tr><th class="confluenceTh">Sl. No</th><th colspan="1" class="confluenceTh">Parameter Name</th><th class="confluenceTh">Parameter Type</th><th class="confluenceTh">Mandatory</th><th class="confluenceTh">Description</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">destination</td><td class="confluenceTd">String</td><td class="confluenceTd">Yes</td><td class="confluenceTd">This is the meeting destination to which a meeting object has to be created. The destination can be a URL or an email address too. The types of possible meeting destinations are listed in the below parameter</td></tr><tr><td class="confluenceTd">2</td><td class="confluenceTd">type</td><td class="confluenceTd">String</td><td class="confluenceTd">No</td><td class="confluenceTd"><p>The types can be one of below,</p><ul><li>MEETING_LINK</li><li>SIP_URI</li><li>CONVERSATION_URL</li><li>PERSONAL_ROOM</li><li>MEETING_LINK</li></ul></td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">Promise&lt;Meeting&gt;</td></tr></tbody></table>

The `meeting` object returned by this create method can be used to perform actions on a meeting like mute/unmute, switch audio, lock meeting and so on.

### Get the list of all Meetings

The SDK can have more than one meeting created at the same time and the list of all the current meetings can be obtained as follows,

```js
const meetingList = webex.meetings.getAllMeetings();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">No</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p>No parameters required</p></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">Map&lt;MeetingId,Meeting&gt;</td></tr></tbody></table>

An example of what would be set to the meetingList constant is:

```json
{
	"3c9628aa-b51d-45c4-9166-1b9f7dafe95e" : { id: "3c9628aa-b51d-45c4-9166-1b9f7dafe95e", ...otherMeetingObjectAttributes },
	"c7d69b95-c9c6-40c1-9138-c6005b8be554": { id: "c7d69b95-c9c6-40c1-9138-c6005b8be554", ...otherMeetingObjectAttributesAndMethods },
}
```

### Syncing the Meetings from Webex Cloud

If the registered user of the SDK already has a meeting scheduled and is running, this API can be used to fetch such meeting objects

```js
await webex.meetings.syncMeetings();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p>No parameters required</p></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">Promise&lt;undefined&gt;</td></tr></tbody></table>

Once this call succeeds, we shall be able to get the synced meetings with `getAllMeetings` method as mentioned below,

```js
await webex.meetings.syncMeetings();
const meetingList = webex.meetings.getAllMeetings();
```

### Fetching Meetings by Attribute

This API will be helpful if you want to fetch a meeting by any other attribute of the meeting object. 

For instance, if you need to fetch a meeting by destination whose value is https://cisco.webex.com/meet/kmadavan :

```js
const meeting = webex.meetings.getMeetingByType("destination","https://cisco.webex.com/meet/kmadavan");
```

<table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">No</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable" style="letter-spacing: 0.0px;"><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Description</th><th class="confluenceTh">Type</th><th class="confluenceTh">Mandatory</th></tr><tr><td class="confluenceTd">attrib</td><td class="confluenceTd">What attribute of meeting you want to fetch data for. Eg. - correlationId, destination, meetingLink</td><td class="confluenceTd">String</td><td class="confluenceTd">Yes</td></tr><tr><td colspan="1" class="confluenceTd">value</td><td colspan="1" class="confluenceTd"><p>What value should the method match with from list of meeting object for the said attrib</p></td><td colspan="1" class="confluenceTd">String</td><td colspan="1" class="confluenceTd">Yes</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">Object&lt;Meeting&gt;</td></tr></tbody></table>

### Fetching PMR Information

PMR a.k.a Personal Meeting Room. This is a meeting with a static URL associated with each user's Webex account. This API will help fetch the current user's PMR information using which one can create and join the same.

```js
const pmr = await webex.meetings.getPersonalMeetingRoom().get();
```

<table class="wrapped confluenceTable"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Asynchronous</strong></td><td class="confluenceTd">Yes</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">No parameters required</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd">Object</td></tr></tbody></table>

Events 
-------

### Meetings Object is Ready

This event is fired when a `meetings` instance is ready. (i.e) The meetings instance will be ready once Webex is ready and the event is fired once all the Meetings instance parameters are set. This can be subscribed to after immediately `Webex.init` as follows,

```js
webex.meetings.on('meetings:ready',() => {
	console.log('Meetings object is ready for device registration');
	// Perform device registration operation
});
```

This event listener won't receive any payload. Any API call via the Meetings instance should be made only upon receiving this event. 

### Meetings is registered

This event is fired when a `meetings` instance is registered after firing the [webex.meetings.register()](#WebSDKWiki|IntroductiontoWebexMeetings-DeviceregistrationforaMeeting) method. It can be listened to as follows,

```js
webex.meetings.on('meetings:registered',() => {
	console.log('Meetings object is ready to perform other operations');
	// Perform operations on meetings object like create, sync etc.,
});
```

### A meeting is added

This event is fired when a meeting is added to the Meetings instance and can be subscribed to as mentioned below,

```js
webex.meetings.on('meeting:added',({type,meeting}) => {
	//Perform operations needed to be done on the specific meeting
});
```

This event receives an object with two attributes in the payload as stated:

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Sl. No</th><th class="confluenceTh">Attribute Name</th><th class="confluenceTh">Value</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">type</td><td class="confluenceTd"><p>One of the following,</p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh">Sl. No</th><th class="confluenceTh">Type</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">1</td><td colspan="1" class="confluenceTd"><p>CREATED</p></td><td colspan="1" class="confluenceTd">The meeting was created from within the SDK</td></tr><tr><td colspan="1" class="confluenceTd">2</td><td colspan="1" class="confluenceTd"><p>INCOMING</p></td><td colspan="1" class="confluenceTd"><br></td></tr><tr><td colspan="1" class="confluenceTd">3</td><td colspan="1" class="confluenceTd">JOIN</td><td colspan="1" class="confluenceTd">The meeting was created using <a href="#WebSDKWiki|IntroductiontoWebexMeetings-SyncingtheMeetingsfromWebexCloud">Sync Meetings API</a></td></tr></tbody></table></div></td></tr><tr><td colspan="1" class="confluenceTd">2</td><td colspan="1" class="confluenceTd">meeting</td><td colspan="1" class="confluenceTd">The Meeting object which can perform several operations on a meeting</td></tr></tbody></table>

### A meeting is removed

This event is fired when a meeting is removed from the Meetings instance and it can be listened to like:

```js
webex.meetings.on('meeting:removed',({meetingId,reason}) => {
	//Perform operations to cleanup the UI that is related to a Meeting
});
```

This event receives an object with two of the following attributes as payload:

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Sl. No</th><th class="confluenceTh">Attribute Name</th><th class="confluenceTh">Value</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">meetingId</td><td class="confluenceTd"><p>The Correlation ID of a meeting</p></td></tr><tr><td colspan="1" class="confluenceTd">2</td><td colspan="1" class="confluenceTd">reason</td><td colspan="1" class="confluenceTd"><p>The meeting could have been removed due to one of the following reasons,</p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh">Sl. No</th><th class="confluenceTh">Reason</th><th class="confluenceTh">Description</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">SELF_REMOVED</td><td class="confluenceTd">If the server or host removed the participant from a meeting</td></tr><tr><td class="confluenceTd">2</td><td class="confluenceTd">FULLSTATE_REMOVED</td><td class="confluenceTd">Removed when meeting is ended by the host (<span style="color: rgb(255,0,0);">Verify once</span>)</td></tr><tr><td colspan="1" class="confluenceTd">3</td><td colspan="1" class="confluenceTd">MEETING_INACTIVE_TERMINATING</td><td colspan="1" class="confluenceTd">Meeting got ended or everyone left the meeting</td></tr><tr><td colspan="1" class="confluenceTd">4</td><td colspan="1" class="confluenceTd">CLIENT_LEAVE_REQUEST</td><td colspan="1" class="confluenceTd">The participant triggered a leave meeting request</td></tr><tr><td colspan="1" class="confluenceTd">5</td><td colspan="1" class="confluenceTd">CLIENT_LEAVE_REQUEST_TAB_CLOSED</td><td colspan="1" class="confluenceTd">The participant triggered a leave meeting request by closing the browser tab</td></tr><tr><td colspan="1" class="confluenceTd">6</td><td colspan="1" class="confluenceTd">NO_MEETINGS_TO_SYNC</td><td colspan="1" class="confluenceTd">A meeting is locally created somehow but doesn't exist in <a href="#WebSDKWiki|IntroductiontoWebexMeetings-SyncingtheMeetingsfromWebexCloud">the cloud server upon trying to sync meetings</a>. At that time, the locally created meeting will be removed for this reason.</td></tr><tr><td colspan="1" class="confluenceTd">7</td><td colspan="1" class="confluenceTd">MEETING_CONNECTION_FAILED</td><td colspan="1" class="confluenceTd">Meeting failed to connect due to ICE candidate failures or firewall issues</td></tr><tr><td colspan="1" class="confluenceTd">8</td><td colspan="1" class="confluenceTd">USER_ENDED_SHARE_STREAMS</td><td colspan="1" class="confluenceTd">The participant stopped sharing their streams (<span style="color: rgb(255,0,0);">Verify if this triggers a meeting:removed event</span>)</td></tr></tbody></table></div></td></tr></tbody></table>

### Network is disconnected

This event is fired when the meetings instance is disconnected from the Webex cloud server or when the browser network is disconnected and it can be subscribed as follows:

```js
webex.meetings.on('network:disconnected',() => {
	//Perform operations to cleanup the UI that is related to a Meeting Leave
});
```

### Network is connected

This event is fired when the meetings instance is connected when the network is already disconnected and it can be subscribed as follows:

```js
webex.meetings.on('network:connected',() => {
	//Perform operations to reconnect Meeting
});
```