- [What is USM (Unified Space Meeting)?](<#WebSDKWiki|USMMigrationGuide-WhatisUSM(UnifiedSpaceMeeting)?>)
- [Migrating from Spark/Space meeting to USM](#WebSDKWiki|USMMigrationGuide-MigratingfromSpark/SpacemeetingtoUSM)
  - [Login user flow](#WebSDKWiki|USMMigrationGuide-Loginuserflow)
  - [Guest-only flow](#WebSDKWiki|USMMigrationGuide-Guest-onlyflow)
  - [FAQ](#faq)
- [What's getting affected](#WebSDKWiki|USMMigrationGuide-What'sgettingaffected)
- [SDK Changes](#WebSDKWiki|USMMigrationGuide-SDKChanges)
- [Meeting Widgets changes](#WebSDKWiki|USMMigrationGuide-MeetingWidgetschanges)
- [Space/Recent Widgets Changes](#WebSDKWiki|USMMigrationGuide-Space/RecentWidgetsChanges)
- [Feature gaps FAQs](#WebSDKWiki|USMMigrationGuide-FeaturegapsFAQs)

This page gives a brief introduction to USM Meeting and then walks through the affected areas followed by changes required in those affected areas in order to use USM Meeting.

## What is USM (Unified Space Meeting)?

USM is the combined experience of **Webex Meetings** (Scheduled Webex Meetings, PMR) and **Space Meetings** (Scheduled Space Meetings, Instant Space Meetings).

So in coalition, it provides the following features:

- Allows to schedule a meeting where all the members of the space will have the meeting information and the same meeting could be sent to other invitees as well.
- A meeting could be instantly started in a space without pre-scheduling it.

Please read through [this comprehensive guide](<https://github.com/webex/webex-js-sdk/wiki/Unified-Space-Meetings-(USM)>) to learn more about USM.

## Migrating from Spark/Space meeting to USM

Earlier in the case of spark/space meeting, not every user was required to have a license in order to create a meeting, instead when a user without the license would create a meeting the meeting would be created on behalf of the licensed user who created the space.

For USM meetings every user needs to have a license in order to create a meeting. In the case of guest users, a Service App (Machine account) will create the meeting for guests to join.

Therefore, the initial stage of transitioning from space to USM involves the management of user licenses:

- Create a [Webex site](https://help.webex.com/en-us/article/naqlzeu/Add-and-manage-a-Webex-site-in-Control-Hub) and re-distribute the licenses among users.
- Create a [Service App](https://developer.webex.com/docs/service-apps) for end-to-end provisioning of users and other features.
- As part of USM, creating a guest user through [Guest Issuer](https://developer.webex.com/docs/guest-issuer) is being deprecated. Now the way to create a guest user would be through a [Service App](https://developer.webex.com/docs/service-apps) tied to a guest site.

### Login user flow

Users with a Webex account can acquire their access token from the [developer portal](https://developer.webex.com/docs/getting-started) by logging in with their authentication details (username/password).

### Guest-only flow 

For guest users, the access token can be obtained via the [Service App](https://developer.webex.com/docs/service-apps).

### FAQ

1. How do I know I'm on spark/space meetings?

2. What is going to change for me when I get migrated to USM?

3. When am I going to be migrated?

4. How do I revert it if anything goes wrong? (Contact Dev Support)


## What's getting affected

The support for direct use of `roomId/spaceId` is being deprecated in **webex-js-sdk** and **Meeting Widgets** to create or join a meeting.

In order to create a meeting the user has to be a licensed user so, it is now required for developers to create a meeting using REST API before they come to use the SDK.

## SDK Changes

Please adhere to the guidelines below to transition from utilizing `roomId/spaceId` to `meetingId/sipUrl` within the SDK.

**Before**

The following code demonstrates how to create a Webex meeting using a specified room ID or space ID:

```js
webex.meetings.create('room-id-or-space-id').then((meeting) => {
  console.log(meeting);
});
```

**After**

**_Step-1_**

Create a meeting by calling the API [https://webexapis.com/v1/meetings](https://webexapis.com/v1/meetings) and obtain a `meetingId` or `sipUrl`.

- Find the full details of the API [here](https://developer.webex.com/docs/api/v1/meetings/create-a-meeting)
- Read through [Integrations](https://developer.webex.com/docs/integrations) and [Service Apps](https://developer.webex.com/docs/service-apps) to use appropriate access tokens.

**_Step-2_**

- Check if USM is enabled - `webex.meetings.config.experimental.enableUnifiedMeetings`
- Toggle to USM by calling `webex.meetings._toggleUnifiedMeetings()` if not already enabled

**_Step-3_**

The code snippet below illustrates the process of creating a Webex meeting using either a meeting ID or a SIP URL:

```js
webex.meetings.create('meeting-id or sipUrl').then((meeting) => {
  console.log(meeting);
});
```

If a `roomId/spaceId` is specified as the meeting destination, the SDK will generate an error with the subsequent code and message:

**Error Code** - 30105

**Error Message** - 'Using the space ID as a destination is no longer supported. Please refer to the [migration guide](https://github.com/webex/webex-js-sdk/wiki/Migration-guide-for-USM-meeting) to migrate to use the meeting ID or SIP address.'

**Note:** Using **_personId_** to create a meeting is still supported. Please use the type as **'PERSON_ID'**.

## Meeting Widgets changes

Please adhere to the guidelines below to transition from utilizing `roomId/spaceId` to `meetingId/sipUrl` within the Meetings Widget.

**Before**

The following code demonstrates how to create a Webex meeting using a specified room ID or space ID:

```js
import { WebexMeetingsWidget } from '@webex/widgets';

import '@webex/widgets/dist/css/webex-widgets.css';

export default function App() {
  return (
    <WebexMeetingsWidget
      style={{ width: '1000px', height: '500px' }} // Substitute with any arbitrary size or use `className`
      accessToken='<ACCESS_TOKEN>'
      meetingDestination='<ROOM_ID>' // NOTICE THIS LINE
    />
  );
}
```

**After**

_**Step-1**_

Use **step-1** from [SDK Changes](#sdk-changes) to obtain `meetingId` or `sipUrl`.

_**Step-2**_

The code snippet below illustrates the process of creating a Webex meeting using either a meeting ID or a SIP URL:

```js
import { WebexMeetingsWidget } from '@webex/widgets';

import '@webex/widgets/dist/css/webex-widgets.css';

export default function App() {
  return (
    <WebexMeetingsWidget
      style={{ width: '1000px', height: '500px' }} // Substitute with any arbitrary size or use `className`
      accessToken='<ACCESS_TOKEN>'
      meetingDestination='<MEETING_ID OR SIP_URL>' // NOTICE THIS LINE
    />
  );
}
```

**Note**: If `spaceId` is passed for `meetingDestination` the widget will throw an error.

## Space/Recent Widgets Changes

In this context, you lack the ability to choose the ID for creating or joining a meeting, so we won't be addressing the deprecation of the `roomId`.

Given that USM mandates a license for each user to participate in meetings, the meet button will be rendered inactive for users without a valid license.

Please read through **step 1** from [SDK Changes](#sdk-changes) to distribute licenses among users.

## Feature gaps FAQs

Q. JoinLink for guest users asks for meeting credentials to allow joining.

A. This is a feature gap between converged and non-converged sites. It will be fixed in the upcoming version v44.1.0
