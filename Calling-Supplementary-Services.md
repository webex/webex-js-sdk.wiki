* [Intoduction](#intoduction)
* [Public APIs](#public-apis)
  * [doHoldResume](#doholdresume)
  * [completeTransfer](#completetransfer)
    * [Blind transfer](#blind-transfer)
    * [Consult transfer](#consult-transfer)
  * [sendDigit](#senddigit)

# Introduction

This document helps in understanding the supplementary services like hold, resume, blind transfer and consult transfer which are available in the Calling SDK.  

Once an inbound/outbound call is in an established state, we have the above-mentioned supplementary services available. To trigger these services we need the call instance, which is created when a call is initialized. Refer to the [Web SDK Wiki | Inbound/Outbound Calls](https://github.com/webex/webex-js-sdk/wiki/Incoming-and-Outgoing-Calls) to understand more about how call instance is created.

The call instance provides us with the doHoldResume and completeTransfer methods. 

Public APIs
-----------

### doHoldResume

The API puts the call on hold or resumes based on the current state of the call. If the call is connected the call will be put on hold. If the call is already held doHoldResume will resume the call.

<table class="relative-table wrapped confluenceTable" style="width: 36.1905%;"><colgroup><col style="width: 16.8067%;"><col style="width: 83.207%;"></colgroup><tbody><tr><th class="confluenceTh">Parameters</th><th class="confluenceTh">--</th></tr><tr><td class="confluenceTd">Returns</td><td class="confluenceTd">void</td></tr></tbody></table>

```java
// Assuming the call(inbound/outbound) is already established and we have the call instance.

call.doHoldResume() // call is put on hold

call.doHoldResume() // call is resumed
```

Post this listen for events on the call object to track the further progress of the call.

If hold action is successful Calling SDK emits a 'held' event. We can listen to this event on the call object.

```java
call.on("held",  (callId: CallId) => {
    // Add code to handle successful hold
}); 
```

If hold action is not successful Calling SDK emits a 'hold\_error' event. We can listen to this event on the call object.

```java
call.on("hold_error", (error: CallError) => {
    // Add code to handle hold error
}); 
```

If resume action is successful Calling SDK emits a 'resumed' event. We can listen to this event on the call object.

```java
call.on("resumed",  (callId: CallId) => {
    // Add code to handle successful resume
}); 
```

if resume action is not successful Calling SDK emits a 'resume\_error' event. We can listen to this event on the call object.

```java
call.on("resume_error", (error: CallError) => {
    // Add code to handle resume error
}); 
```

### completeTransfer

The API is used to initiate call transfers. Calling SDK supports two types of transfers: blind transfer and consult transfer. The API accepts 3 arguments transferType, transferCallID, transferTarget.

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col><col></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th colspan="1" class="confluenceTh">Name</th><th colspan="1" class="confluenceTh">Description</th><th colspan="1" class="confluenceTh">Values</th><th colspan="1" class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">&nbsp;transferType</td><td class="confluenceTd">&nbsp;Type of transfer. transferType controls which type of transfer is triggeref<br><br>&nbsp;</td><td class="confluenceTd"><p><span class="inline-comment-marker" data-ref="1263b625-96fc-49ad-a7a3-5e94f1d265bc"><strong><em>enum</em></strong> TransferType</span></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh"><em>BLIND</em></th><th class="confluenceTh"><em>CONSULT</em></th></tr></tbody></table></div></td><td class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd">transferCallId</td><td class="confluenceTd"><p><span style="color: rgb(0,51,102);">Call Id where the current call will be merged for consult transfers.</span></p></td><td class="confluenceTd"><p><strong><em><span class="inline-comment-marker" data-ref="c188c0d4-8d44-4329-8a2b-1e9c553ca949">CallId&lt;string&gt;</span></em></strong></p><p><br></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">transferTarget</td><td class="confluenceTd">Destination for blind transfer.</td><td class="confluenceTd"><em><strong>string</strong></em></td><td class="confluenceTd">No</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(0,51,102);">void</span></p></td></tr></tbody></table>

  

#### Blind Transfer

Blind transfer involves transferring a call to a destination without first consulting with the new user, to whom we are transferring the call to. To initiate a blind transfer we need to set the transferType to 'BLIND' and provide the transferTarget. For blind transfer transferTarget is a mandatory argument, if not provided transfer will fail. transferCallId is not required for blind transfer.

  

```java
const call = line.makeCall()
const destination = '123456789'
call.completeTransfer(TransferType.BLIND, undefined, destination); // Note: transferCallId is used for consult transfer, should be undefined for blind transfer
```

#### Consult Transfer

Consult transfer involves consulting with the new user before transferring the call to them. To initiate a consult transfer we need to set the transferType to 'CONSULT' and provide the transferCallId. For consult transfer transferCallId is a mandatory argument, if not provided transfer will fail. transferTarget is not required for consult transfer.

A typical consult transfer flow is given below.

1.  UserA calls UserB. At this point, any of the users can transfer the call.
2.  Let's assume UserB wants to transfer the call. UserB will first have to put UserA on hold.
3.  Now UserB will be able to dial out to UserC.
4.  Once UserC answers, UserB and UserC will be in a connected call while UserA is on hold.
5.  UserB can initiate the consult transfer using completeTransfer API.
6.  CallId between UserA and UserB is the transferCallId here hence pass this in the API.
7.  If the transfer is successful, UserA and UserC will be on a call and UserB will get disconnected from both the calls.

  

```java
//callAB -> call between UserA and UserB
//callBC -> call between UserB and UserC

//UserA calls UserB
const callAB = line.makeCall() 

//UserB puts UserA on hold
callAB.doHoldResume() 

//UserB calls UserC
const callBC = line.makeCall() 

//UserB completes the transfer
callAB.completeTransfer(TransferType.CONSULT, CallBC.getCallId()) 
```

If transfer is not successful Calling SDK emits a 'transfer\_error' event. We can listen to this event on the call object.

```java
call.on("transfer_error", (error: CallError) => {
    // Add code to handle transfer error
}); 
```

CallError object contains the following members:

*   message: ErrorMessage - Description of error in the callingClient
*   context: ErrorContext
*   type: ERROR\_TYPE Type of error in the callingClient.
*   correlationId: string - Correlation ID of the call that faced the issue
*   errorLayer: ERROR\_LAYER - Layer at which error occurred 'media' or 'call\_control'

### sendDigit

This API is used to send a DTMF digit on an established call, one example where this is required is when interacting with an IVR navigation. Users may send DTMF digits corresponding to menu options.

API accepts a string representing the DTMF digit to be sent during the active call as a parameter.

<table class="relative-table wrapped confluenceTable" style="width: 25.1214%;"><colgroup><col style="width: 45.2785%;"><col style="width: 54.7215%;"></colgroup><tbody><tr><th class="confluenceTh">Parameters</th><th class="confluenceTh">string</th></tr><tr><td class="confluenceTd">Returns</td><td class="confluenceTd">void</td></tr></tbody></table>

```java
const call = line.makeCall()
call.sendDigit('1')
```