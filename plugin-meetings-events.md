```js
// Public events developers are meant to see and use. 
export const EVENT_TRIGGERS = {
  // meetings object
  MEETINGS_READY: 'ready',
  MEETING_ADDED: 'created',
  MEETING_REMOVED: 'deleted', 

  // meeting object
  MEDIA_AUDIO_CHANGED: 'audio updated',
  MEDIA_VIDEO_CHANGED: 'video updated',
  MEDIA_READY: 'media ready',
  MEDIA_STOPPED: 'media stopped',
  MEDIA_UPDATE: 'media updated',
  MEETING_STARTED_SHARING_LOCAL: 'local sharing started',
  MEETING_STOPPED_SHARING_LOCAL: 'local sharing stopped',
  MEETING_RINGING: 'ringing started',
  MEETING_RINGING_STOP: 'ringing stopped',
  MEETING_SELF_LOBBY_WAITING: 'user entered lobby',
  MEETING_SELF_GUEST_ADMITTED: 'user admitted',
  MEETING_RECONNECTION_STARTING: 'reconnection started',
  MEETING_RECONNECTION_SUCCESS: 'reconnection succeeded',
  MEETING_RECONNECTION_FAILURE: 'reconnection failed',

  // members object
  MEMBERS_UPDATE: 'updated',
  MEMBERS_CONTENT_UPDATE: 'shares updated',
  MEMBERS_HOST_UPDATE: 'host updated',
  MEMBERS_SELF_UPDATE: 'user updated',
};

// Internal events that could be made public. 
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