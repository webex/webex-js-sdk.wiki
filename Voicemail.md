/\*<!\[CDATA\[\*/ div.rbtoc1697082296524 {padding: 0px;} div.rbtoc1697082296524 ul {list-style: disc;margin-left: 0px;} div.rbtoc1697082296524 li {margin-left: 0px;padding-left: 0px;} /\*\]\]>\*/

*   [Introduction](#WebSDKWiki|Voicemail-Introduction)
*   [Initializing the VoicemailClient](#WebSDKWiki|Voicemail-InitializingtheVoicemailClient)
*   [Voicemail Information API](#WebSDKWiki|Voicemail-VoicemailInformationAPI)
    *   [Voicemail Response Object](#WebSDKWiki|Voicemail-VoicemailResponseObject)
    *   [Fetching Voicemail List](#WebSDKWiki|Voicemail-FetchingVoicemailList)
    *   [Fetching Voicemail Summary](#WebSDKWiki|Voicemail-FetchingVoicemailSummary)
    *   [Fetching Voicemail Transcription](#WebSDKWiki|Voicemail-FetchingVoicemailTranscription)
*   [Voicemail Action APIs](#WebSDKWiki|Voicemail-VoicemailActionAPIs)
    *   [Marking Voicemail As Read](#WebSDKWiki|Voicemail-MarkingVoicemailAsRead)
    *   [Marking Voicemail As Unread](#WebSDKWiki|Voicemail-MarkingVoicemailAsUnread)
    *   [Deleting a Voicemail](#WebSDKWiki|Voicemail-DeletingaVoicemail)

**Introduction**
----------------

The Calling SDK consists of various modules which are created at the time of it's initialization. VoicemailClient is one of these modules. Refer to the [Getting Started documentation](https://confluence-eng-gpk2.cisco.com/conf/x/8XOcFg) to understand how calling instance is created and different modules are instantiated. VoicemailClient offers variety of functions which are covered below in this document in detail. 

The voicemail client instance needs to be initialized in order to fetch the voicemail backend.

Initializing the VoicemailClient 
---------------------------------

  

```javascript
   const voicemailClient = calling.voicemailClient; 
   const initResponse = await voicemailClient.init();
```

Voicemail Information API
-------------------------

### Voicemail Response Object

This is the response type returned by the voicemail client for the various functionalities invoked. 

**VoicemailResponseEvent**

```javascript
{
  statusCode: number;
  data: {
    voicemailList?: MessageInfo[];
    voicemailContent?: {
      type: string | null;
      content: string | null;
    };
    voicemailSummary?: SummaryInfo;
    voicemailTranscript?: string | null;
    error?: string;
  };
  message: string | null;
};
```

### **Fetching Voicemail List**

Retrieves the voicemails present in the voicemail box of the user.

```javascript
   const voicemailListResponse = await voicemailClient.getVoicemailList(OFFSET, OFFSETLIMIT, SORT.DESC, true);
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p class="auto-cursor-target">options</p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th colspan="1" class="confluenceTh">Name</th><th colspan="1" class="confluenceTh">Description</th><th colspan="1" class="confluenceTh">Values</th><th colspan="1" class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">&nbsp;sort</td><td class="confluenceTd">&nbsp;Sorting order of voicemail list (ASC | DESC).<br>&nbsp;</td><td class="confluenceTd"><p><em><strong>String</strong></em></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><td class="confluenceTd"><em><strong>ASC</strong></em></td><td class="confluenceTd"><em><strong>DESC</strong></em></td></tr></tbody></table></div></td><td class="confluenceTd">yes</td></tr><tr><td class="confluenceTd">offset</td><td class="confluenceTd"><p>Number of records to skip.</p><p><br></p></td><td class="confluenceTd"><p><em><strong>Number</strong></em></p><p><br></p></td><td class="confluenceTd">yes</td></tr><tr><td class="confluenceTd">offsetLimit</td><td class="confluenceTd">&nbsp;Number of voicemail list to fetch from the offset.<br><br></td><td class="confluenceTd"><p><em><strong>String</strong></em></p></td><td class="confluenceTd">yes</td></tr><tr><td colspan="1" class="confluenceTd">refresh</td><td colspan="1" class="confluenceTd">&nbsp;Refresh the list of voicemails from backend.</td><td colspan="1" class="confluenceTd"><em><strong>Boolean</strong></em></td><td colspan="1" class="confluenceTd">yes</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,51,102);"><span class="inline-comment-marker" data-ref="6156e8fb-0fb1-4f2a-98c9-658ece2eebfb"><strong>Promise&lt;VoicemailResponseEvent&gt;</strong></span></span><strong><br></strong></td></tr></tbody></table>

### **Fetching Voicemail Summary**

Fetches the count for various categories of voicemails in the user's mailbox. This API response consists of counts for new voicemails received, new urgent voicemails received, old voicemail and old urgent voicemails.

  

```javascript
  const voicemailSummaryResponse = await voicemailClient.getVoicemailSummary();
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">--</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,0);"><strong><span style="color: rgb(0,51,102);">Promise&lt;VoicemailResponseEvent&gt;</span><br></strong></span></td></tr></tbody></table>

An example of the response for voicemail Summary

```javascript
{
	statusCode: 200,
    data: {
	    voicemailSummary: {
        	newMessages: 2,
        	newUrgentMessages: 1,
        	oldMessages: 3,
        	oldUrgentMessages: 2,
        },	
	},
    message: SUCCESS,
};
```

  

### **Fetching Voicemail Transcription**

This API helps in fetching the transcript of a voicemail. The messageID of the voicemail is passed while calling this function.

**Note:** An example of the messageID stored in the voicemail client is located in the code box below. Please note that the entire string is used as an ID.

```javascript
v2.0/user/69fde5ad-fb8b-4a1b-9998-b0999e95719b/VoiceMessagingMessages/dfe55899-1f55-474f-8f00-bc5915757070
```

The function is called using the statement below.

```javascript
  const voicemailTranscriptResponse = await voicemailClient.getVMTranscript(messageID);
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><span style="color: rgb(0,51,102);"><strong><span style="color: rgb(23,43,77);">messageID&lt;string&gt;</span>&nbsp;</strong></span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,51,102);"><strong>Promise&lt;VoicemailResponseEvent&gt;</strong></span></td></tr></tbody></table>

An example of the response received while fetching the transcript

```javascript
{
	statusCode: 200,
    data: {
		transcript: "Transcript text",
	},
    message: READY | FAILURE | NA | PENDING,
};
```

**Note:** The transcript object will populate the string only when the transcription is complete and READY. FAILURE indicates that the voicemail service was unable to transcribe the voicemail, while PENDING indicates that transcription is in progress. NA indicates that transcription is not enabled for the user's voicemails.

Voicemail Action APIs
---------------------

### **Marking Voicemail As Read**

This API helps in marking the voicemail as Read for the given messageID..

```javascript
  const voicemailMarkAsReadResponse = await voicemailClient.voicemailMarkAsRead(messageID);
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p class="p1"><strong><span style="color: rgb(0,51,102);">messageID&lt;string&gt;</span></strong></p></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,51,102);"><strong>Promise&lt;VoicemailResponseEvent&gt;</strong></span></td></tr></tbody></table>

  

An example of the response while marking a voicemail read.

```javascript
{
	statusCode: 200,
    data: {},
    message: SUCCESS,
};
```

### **Marking Voicemail As Unread**

This API helps in marking the voicemail as Unread for the given messageID.  

```javascript
  const voicemailMarkAsUnreadResponse = await voicemailClient.voicemailMarkAsUnread(messageID);
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p><span style="color: rgb(0,51,102);">&nbsp;<strong><span style="color: rgb(0,51,102);">messageID&lt;string&gt;</span>&nbsp;</strong></span></p></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,51,102);"><strong>Promise&lt;VoicemailResponseEvent&gt;</strong></span></td></tr></tbody></table>

An example of the response received while marking the voicemail unread.

```javascript
{
	statusCode: 200,
    data: {},
    message: SUCCESS,
};
```

### **Deleting a** **Voicemail**

 This API helps in deleting the voicemail for the given messageID.

```javascript
  const voicemailDeleteResponse = await voicemailClient.deleteVoicemail(messageID);
```

  

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><strong><span style="color: rgb(23,43,77);">messageID&lt;string&gt;</span>&nbsp;</strong><span style="color: rgb(0,51,102);">&nbsp;</span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(0,51,102);"><strong>Promise&lt;VoicemailResponseEvent&gt;</strong></span></p></td></tr></tbody></table>

  

An example of the response received while deleting a voicemail from the user's mailbox.

```javascript
{
	statusCode: 200,
    data: {},
    message: SUCCESS,
};
```