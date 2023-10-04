
<h2><ac:structured-macro ac:name="toc" ac:schema-version="1" ac:macro-id="fb34d941-d955-465e-953c-bfbc251ce1c5" />Introduction</h2>
<p><ac:inline-comment-marker ac:ref="848de8c3-cd6b-4c75-9b65-4c0c53186271">This document helps in understanding the supplementary services like hold, resume, blind transfer and consult transfer which are available in the Calling SDK.<br /></ac:inline-comment-marker></p>
<p><ac:inline-comment-marker ac:ref="848de8c3-cd6b-4c75-9b65-4c0c53186271">Once an inbound/outbound call is in an established state, we have the above-mentioned supplementary services available. To trigger these services we need the call instance, which is created when a call is initialized. </ac:inline-comment-marker><span style="color: rgb(23,43,77);">Refer to the<span> <ac:link><ri:page ri:content-title="Web SDK Wiki | Inbound/Outbound Calls" /></ac:link></span></span> to understand more about how call instance is created.</p>
<p>The call instance provides us with the doHoldResume and completeTransfer methods.&nbsp;</p>
<h2><ac:inline-comment-marker ac:ref="04e0e25a-97f8-4b19-88aa-156d08bc9a67"><ac:inline-comment-marker ac:ref="a334c07e-7da2-4266-9b13-6d622439b894">Public APIs</ac:inline-comment-marker></ac:inline-comment-marker></h2>
<h3><ac:inline-comment-marker ac:ref="04e0e25a-97f8-4b19-88aa-156d08bc9a67"><ac:inline-comment-marker ac:ref="24aef42e-30c4-423c-935f-b7f962357159">doHoldResume</ac:inline-comment-marker></ac:inline-comment-marker></h3>
<p>The API puts the call on hold or resumes based on the current state of the call. If the call is connected the call will be put on hold. If the call is already held doHoldResume will resume the call.</p>
<table class="relative-table wrapped" style="width: 36.1905%;"><colgroup><col style="width: 16.8067%;" /><col style="width: 83.207%;" /></colgroup>
<tbody>
<tr>
<th>Parameters</th>
<th>--</th></tr>
<tr>
<td>Returns</td>
<td>void</td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p>

```js
// Assuming the call(inbound/outbound) is already established and we have the call instance.

call.doHoldResume() // call is put on hold

call.doHoldResume() // call is resumed
```

<p class="auto-cursor-target">Post this listen for events on the call object to track the further progress of the call.</p>
<p class="auto-cursor-target">If hold action is successful Calling SDK emits a 'held' event. We can listen to this event on the call object.</p>

```js
call.on("held",  (callId: CallId) => {
    // Add code to handle successful hold
}); 
```

<p class="auto-cursor-target">If hold action is not successful Calling SDK emits a 'hold_error' <ac:inline-comment-marker ac:ref="43099033-1a7b-49d2-ae04-6cf96f885a12">event</ac:inline-comment-marker>. We can listen to this event on the call object.</p>

```js
call.on("hold_error", (error: CallError) => {
    // Add code to handle hold error
});
```
<p class="auto-cursor-target">If resume action is successful Calling SDK emits a 'resumed' event. We can listen to this event on the call object.</p>

```js
call.on("resumed",  (callId: CallId) => {
    // Add code to handle successful resume
});
```
<p class="auto-cursor-target">if resume action is not successful Calling SDK emits a 'resume_error' event. We can listen to this event on the call object.</p>

```js
call.on("resume_error", (error: CallError) => {
    // Add code to handle resume error
}); 
```
<h3 class="auto-cursor-target">completeTransfer</h3>
<p class="auto-cursor-target">The <ac:inline-comment-marker ac:ref="ccd6f8ed-b062-44fe-a5e6-093c43381261">API</ac:inline-comment-marker> is used to initiate call transfers. Calling SDK<ac:inline-comment-marker ac:ref="6b391f2d-cc06-4b28-a6a8-3ed47f8eac0e"> supports</ac:inline-comment-marker> two types of transfers: blind transfer and consult transfer. The API accepts 3 arguments transferType, transferCallID, transferTarget.</p>
<table class="relative-table wrapped" style="width: 56.4384%;"><colgroup><col /><col /></colgroup>
<tbody>
<tr>
<td class="highlight-#f4f5f7" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td>
<td>
<p class="auto-cursor-target"><br /></p>
<table class="wrapped">
<tbody>
<tr>
<th colspan="1">Name</th>
<th colspan="1">Description</th>
<th colspan="1">Values</th>
<th colspan="1">Required</th></tr>
<tr>
<td>&nbsp;transferType</td>
<td>&nbsp;Type of transfer. transferType controls which type of transfer is triggeref<br /><br />&nbsp;</td>
<td>
<p><ac:inline-comment-marker ac:ref="1263b625-96fc-49ad-a7a3-5e94f1d265bc"><strong><em>enum</em></strong> TransferType</ac:inline-comment-marker></p>
<table class="wrapped">
<tbody>
<tr>
<th><em>BLIND</em></th>
<th><em>CONSULT</em></th></tr></tbody></table>
<p class="auto-cursor-target"><br /></p></td>
<td>Yes</td></tr>
<tr>
<td>transferCallId</td>
<td>
<p><span style="color: rgb(0,51,102);">Call Id where the current call will be merged for consult transfers.</span></p></td>
<td>
<p><strong><em><ac:inline-comment-marker ac:ref="c188c0d4-8d44-4329-8a2b-1e9c553ca949">CallId&lt;string&gt;</ac:inline-comment-marker></em></strong></p>
<p><br /></p></td>
<td>No</td></tr>
<tr>
<td>transferTarget</td>
<td>Destination for blind transfer.</td>
<td><em><strong>string</strong></em></td>
<td>No</td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p></td></tr>
<tr>
<td class="highlight-#f4f5f7" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td>
<td colspan="1">
<p><span style="color: rgb(0,51,102);">void</span></p></td></tr></tbody></table>
<p><br /></p>
<h4>Blind Transfer</h4>
<p>Blind transfer involves transferring a call to a destination without first consulting with the new user, to whom we are transferring the call to. <ac:inline-comment-marker ac:ref="ade6842f-07bf-45c1-912f-0297582f89b6">To initiate a blind transfer we need to set the transferType to 'BLIND' and provide the transferTarget. For blind transfer transferTarget is a mandatory argument, if not provided transfer will fail. transferCallId is not required for blind transfer.</ac:inline-comment-marker></p>
<p><br /></p>

```js
const call = line.makeCall()
const destination = '123456789'
call.completeTransfer(TransferType.BLIND, undefined, destination); // Note: transferCallId is used for consult transfer, should be undefined for blind transfer
```

<h4>Consult Transfer</h4>
<p>Consult transfer involves consulting with the new user before transferring the call to them. To initiate a consult transfer we need to set the transferType to 'CONSULT' and provide the transferCallId. For consult transfer transferCallId is a mandatory argument, if not provided transfer will fail. transferTarget is not required for consult transfer.</p>
<p>A typical consult transfer flow is given below.</p>
<ol>
<li>UserA calls UserB. At this point, any of the users can transfer the call.</li>
<li>Let's assume UserB wants to transfer the call. UserB will first have to put UserA on hold.</li>
<li>Now UserB will be able to dial out to UserC.</li>
<li>Once UserC answers, UserB and UserC will be in a connected call while UserA is on hold.</li>
<li>UserB can initiate the consult transfer using completeTransfer API.</li>
<li>CallId between UserA and UserB is the transferCallId here hence pass this in the API.</li>
<li>If the transfer is successful, UserA and UserC will be on a call and UserB will get disconnected from both the calls.</li></ol>
<p><br /></p>

```js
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

<p class="auto-cursor-target">If transfer is not successful Calling SDK emits a 'transfer_error' event. We can listen to this event on the call object.</p>

```js
call.on("transfer_error", (error: CallError) => {
    // Add code to handle transfer error
}); 
```
<p>CallError object contains the following members:</p>
<ul style="text-decoration: none;">
<li>message: ErrorMessage - Description of error in the callingClient</li>
<li>context: ErrorContext</li>
<li>type: ERROR_TYPE Type of error in the callingClient.</li>
<li>correlationId: string - Correlation ID of the call that faced the issue</li>
<li>errorLayer: ERROR_LAYER - Layer at which error occurred 'media' or 'call_control'</li></ul>
<h3>sendDigit</h3>
<p><ac:inline-comment-marker ac:ref="a7cd186c-4b14-480d-a24e-425616bca4cd">This API is used to send a DTMF digit on an established call, one example where this is required is when interacting with an IVR navigation. Users may send DTMF digits corresponding to menu options.</ac:inline-comment-marker></p>
<p>API accepts a string representing the DTMF digit to be sent during the active call as a parameter.</p>
<table class="relative-table wrapped" style="width: 25.1214%;"><colgroup><col style="width: 45.2785%;" /><col style="width: 54.7215%;" /></colgroup>
<tbody>
<tr>
<th>Parameters</th>
<th>string</th></tr>
<tr>
<td>Returns</td>
<td>void</td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="3e63e16e-5d55-4e9b-9fc0-aad8037296a1"><ac:plain-text-body><![CDATA[const call = line.makeCall()
call.sendDigit('1')]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p>