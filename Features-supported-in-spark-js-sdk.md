Welcome to the spark-js-sdk wiki!

Login
SyncAllMeeting
SyncAllCalender
SyncRecentCalls ??
getRechabilityInformation

ShowObtp If there is an existing active Meeting 
UI should handle the calendar obtp before 5 min scenario // handle that in the calendar service

### 1:1 calls
Incoming Call notification->Alert api -> reject
Incoming Call notification->Alert api -> Answer ->1:1 always the call setup should happen
Add call join matrix as this will be more accurate. Need to split JoinCall and addMEdia seperately and sum them later
person information sent as part of the incoming call notification

-- If a user adds a third user to the 1:1 call the meeting type changes from **`ONE_ON_ONE`** to meeting **`MEETING`** there is also a third type **'WEBEX_MEETING'**

### Joining meeting (WEBEX_MEETING)

Joining a meeting via obtp: 
   The meeting object is already updated with the events and we know if the host as joined or not so
    1) We can just join the meeting and parse the locus then be in lobby.
    2) As we have the updated meeting object we can just show the lobby
Lobby: 
    The user will be in the lobby screen. Will still get all the participants update
OnHost join we send an event.   **Should we not send the media until the host joins ??**

If the host starts the meeting : The meeting object should contain the permissions for recording , lock Meeting and dialpad etc

Assign a Host scenario
join as a host or participant --> ** Need to revisit this as in the SDK we should give an option always** 


### Joining Space Meeting (Either backed by WebEx or normal)
 
Add guest user and let them in
Still need to add PSTN features to the ongoing meeting.

### Device features 

### kitchen sink app 

## Work Pending
* Add joinWithMedia
* cleanup method in meeting for cleaning the streams 
* Add alerted event to the locus info
remove partner in meeting
changed the constant files to define full name. // add comments about locus constants 
1) State machine for 1:1 and webex meeting 
2) change the state to ENDED and deleting the 1:1 meeting
// If we get an delayed event after ending a Meeting how to handle the scenario ?? 
  a) parse the locus object before creating the meeting object then decide if the call was previously ended 
  b) Try getting full locus if possible then decide 
  iii) Maintain a recent Call/Meeting stats internally or previous meeting object
3) For space and WebEx Meeting we should keep the obtp and meeting object 
   a) Until the host ends or the calendar meeting is over 
   ii) If a meeting object doesnt get any event withIn a min or 2 . Sync the meeting
4) Determine what is exactly needed in the meeting object to be exposed outside(check the web client meeting object)
5) Change the device Type to WEB.
https://sqbu-github.cisco.com/WebExSquared/wdm/blob/master/integration/src/main/java/com/cisco/wx2/wdm/integration/WdmTest.java#L235-L238
https://sqbu-github.cisco.com/WebExSquared/wdm/blob/master/dto/src/main/java/com/cisco/wx2/dto/wdm/DeviceType.java#L12-L39
6) Fix reconnect 
   a) check for ice failures and if not recovered . do reconnect (done)
   b) Always sync the meeting after a reconnect. as mercury event might have go missed. Only do it for non delta 
   calls.
   c) Measure time of reconnect from mercury connect to media establishment.
7) Check with locus Team . If you start receiving delta event you will always keep receiving delta event . It wont move back to normal events ?
8) PSTN dial in and dial out feature
9) add Recording and lock meeting feature, Move Call , assign host and leave 
10) Fix calendar plugin for scheduling a meeting and getting all the scheduled meeting including there operation
    - also syncing the meeting info if needed
    - return object type and there values for scheduled meeting.
11)** Determine how to access a particular meeting in side the child modules, like member or locus-info . (Meeting Collection)
12) Fix all the participants event and there individual operations. Mute unmute , info, audio video status
13) Call Analyzer implementation
14) get call stats
15) Add meeting-plugin to the sample app demo

** check  how to create webex test users or create a pool of test users to test webex meetings
* Clean kitchen sink app
* re visit all the client side api
* Where does white board come into picture 
* PMR related feature, ??  should go in calendar or user specific plugin
* Logging
* Error Handling
* research on metric for both SDK and web client
* List all the test cases need to be handled 
* Automation (HeadLess browser as well as kitchen sink app)
  Advantage : can run automation faster to check all the events apis we can mock the request if needed

