TBD

This document describes how to migrate the existing SDK using spaceId to start there meeting for guest to guest, login user to a modern webex meeting flow which provides advanced functionality like (recoding , transcripts etc ) with it 

TBD

context : usm , what gets affects(SDK, widgets), wiki USM

    If you are on spark meeting/space meeting -> server app docs

SDK
   
   Room ID: context, you need a license to start a meeting in space so we want developers to create meetings before they come to the sdk

            steps 1: /meetings api
            step 2: password and host docs 
            
            behavior: paid user, consumer org, guest user -> separate doc link

    Person Id: should be supported as it is, we need to provide "PERSON_ID" type as part of the create 

    ongoing meeting: if trying to join an ongoing meeting by calling the /meetings end point it will return the same meeting info
(Check if guest and gmail uses get the same meeting info when they do create meeting for a space that has already started)

Widgets [Both need to be migrated to V2 meetings]

  Space widgets/recent widgets
     
       1) if you don't have licence you cannot start meeting in a space 
       2) cross org users wont see the meet button
       3) internally we will convert the room id to the conversation URl and pass it to the SDK (In space widgets, we already conversation URL, If not then we need to fetch the conversation URL) + should be a v2 meeting 

  Meetings widgets

  access token, room ID -> /meetings/create -> meeting ID/sip address -> to widget
        
       1) throw an error when someone passes the room ID -> follow the migration guide using USM meeting
       2) use 
```
import {      
  // @ts-ignore
  deconstructHydraId,
} from '@webex/common';
```

 to determine if its a room id or not
       3) instruction on how to fetch the meeting info for an ongoing space meeting and pass the meeting id or sip address 


