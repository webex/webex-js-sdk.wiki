```js
// JP's comments
webex = new WebexSdk(userToken); 
webex.meetings.listen().then() => { 
webex.meetings.on("started", meeting) => {handle call started webhook} 
webex.meetings.on("invited", meeting) => {handle call membership invited state} 
webex.meetings.on("joined", meeting) => {handle call membership joined state} … 
webex.meetings.on("ended", meeting) => {handle call ended state}

// Public events developers are meant to see and use. 
export const EVENT_TRIGGERS = {
  // meetings object
  MEETINGS_READY: 'plugin ready', // plugin ready
  MEETING_ADDED: 'meeting added', // meeting added (started (added, created, initialized, ready?)
  MEETING_REMOVED: 'meeting removed', // meeting removed (deleted?)
  // revisit "meetings" with an "S"

  // meeting object
  MEDIA_READY: 'media started', // started?
  MEDIA_STOPPED: 'media ended',
  MEDIA_UPDATE: 'media updated',
  // SELF
  MEDIA_AUDIO_CHANGED: 'audio updated', // AUDIO_... // "forced" property or "self" // who muted me? include the member
  MEDIA_VIDEO_CHANGED: 'video updated', // VIDEO_...
  MEETING_STARTED_SHARING_LOCAL: 'local sharing started',
  MEETING_STOPPED_SHARING_LOCAL: 'local sharing ended',
  MEETING_RINGING: 'ringing started',
  MEETING_RINGING_STOP: 'ringing ended',
  MEETING_SELF_LOBBY_WAITING: 'entered lobby', // entered lobby
  MEETING_SELF_GUEST_ADMITTED: 'admitted', // admitted
  MEETING_RECONNECTION_STARTING: 'reconnection started',
  MEETING_RECONNECTION_SUCCESS: 'reconnection succeeded',
  MEETING_RECONNECTION_FAILURE: 'reconnection failed',

  // members object
  MEMBERS_UPDATE: 'updated',
  MEMBERS_CONTENT_UPDATE: 'shares updated',
  MEMBERS_HOST_UPDATE: 'host updated',
  MEMBERS_SELF_UPDATE: 'user updated', // updated?
};

// Internal events - out of scope, but keeping here for reference. 
export const EVENTS = {
  SELF_UNADMITTED_GUEST: 'attendee waiting',
  SELF_ADMITTED_GUEST: 'attendee admitted',

  DESTROY_MEETING: 'meeting completed',
  REMOTE_ANSWERED_DECLINED: 'participant responded',

  LOCUS_INFO_UPDATE_PARTICIPANTS: 'locus participants updated',
  LOCUS_INFO_UPDATE_HOST: 'locus host updated',
  LOCUS_INFO_UPDATE_MEDIA_SHARES: 'locus shares updated',
  LOCUS_INFO_UPDATE_SELF: 'locus user updated',
  LOCUS_INFO_UPDATE_URL: 'locus URL updated',

  STATS_UPDATE: 'stats updated',
  ANALYSIS_FAILURE: 'stats analysis failed'
};
```