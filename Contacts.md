*   [Introduction](#WebSDKWiki|Contacts-Introduction)
*   [Instantiating the ContactClient](#WebSDKWiki|Contacts-InstantiatingtheContactClient)
*   [Contact API](#WebSDKWiki|Contacts-ContactAPI)
    *   [Fetching Contacts](#WebSDKWiki|Contacts-FetchingContacts)
    *   [Create Contact](#WebSDKWiki|Contacts-CreateContact)
    *   [Delete Contact](#WebSDKWiki|Contacts-DeleteContact)
*   [Contacts Group API](#WebSDKWiki|Contacts-ContactsGroupAPI)
    *   [Creating Contact Group](#WebSDKWiki|Contacts-CreatingContactGroup)
    *   [Deleting Contact Group](#WebSDKWiki|Contacts-DeletingContactGroup)

# Introduction

The Calling SDK consists of various modules which are created at the time of its initialization. Among these integral modules, one noteworthy component is the ContactClient. To gain a comprehensive understanding of how to initiate a calling instance and instantiate these diverse modules, we strongly recommend consulting our "[Getting Started documentation](https://confluence-eng-gpk2.cisco.com/conf/x/8XOcFg)". This resource will walk you through the step-by-step process of creating a calling instance and provide insights into the instantiation of various modules. By the end of this document, you will have a solid grasp of how to leverage contactClient to enhance your application's calling capabilities and create a seamless user experience.

# Instantiating the ContactClient


```javascript
 const contacts = calling.contactClient;
```

# Contact API

## Fetching Contacts

This API is used to retrieve the contacts and respective contact groups for a user.

```javascript
  const contactListResponse = await contacts.getContacts();  
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd">--</td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,0);"><strong><span style="color: rgb(0,51,102);"><a href="#WebSDKWiki|Contacts-contactResponse">Promise&lt;ContactResponse&gt;</a></span><br></strong></span></td></tr></tbody></table>

**Contact Response**

This is the response type returned by the contact client for the various functionalities invoked. 

```javascript
{
  statusCode: number;
  data: {
    contacts?: Contact[];
    groups?: ContactGroup[];
    contact?: Contact;
    group?: ContactGroup;
    error?: string;
  };
  message: string | null;
};
```

An example of the response for `getContacts()` api successful retrieval of contacts. You can also observe that only `contacts`  and  `groups` attributes are present in it. 

```javascript
{
    "statusCode": 200,
    "data": {
        "contacts": [
            {
                "meta": {
                    "created": "2023-08-31T13:19:15.631Z",
                    "lastModified": "2023-08-31T13:19:15.631Z"
                },
                "contactId": "bd8c0601-e2d6-48ff-8559-72fec60131ad",
                "contactType": "CUSTOM",
                "avatarUrlDomain": "avatar-prod-us-east-2.webexcontent.com",
                "displayName": "John Doe",
                "phoneNumbers": [
                    {
                        "type": "work",
                        "value": "1232323"
                    }
                ],
                "encryptionKeyUrl": "kms://cisco.com/keys/ed180173-04ac-****-****-a9f0155f902f",
                "isMigration": false,
                "ownerId": "a126d98a-6570-487b-87a5-933dd3e97539",
                "groups": [
                    "f5d524df-3479-43c6-a7fd-5fab47b87cab"
                ]
            }
        ],
        "groups": [        
            {
                "meta": {
                    "created": "2021-05-05T09:39:35.067Z",
                    "lastModified": "2021-05-05T09:39:35.067Z"
                },
                "groupId": "1b2af605-de8a-469f-b5ba-9becdae8b67d",
                "groupType": "NORMAL",
                "ownerId": "a126d98a-6570-487b-87a5-933dd3e97539",
                "displayName": "Other contacts",
                "encryptionKeyUrl": "kms://cisco.com/keys/ed180173-04ac-415f-8665-a9f0155f902f",
                "isMigration": false
            }
        ]
    },
    "message": "SUCCESS"
}
```

 **Note**: If a user doesn't have any groups associated with the account, the SDK will create default group names "**Other contacts**".

## Create Contact

This API helps to create the contact for the user. There are two ways to create contacts.

1.  **CUSTOM** - These are the contacts created by user manually that are not present in user's organization. 
2.  **CLOUD** - These are Directory Contacts of the user's organization.

  

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Operation</th><th class="confluenceTh">contactType</th><th class="confluenceTh">Required Parameters</th></tr><tr><td class="confluenceTd">Creating Personal contacts</td><td class="confluenceTd">CUSTOM</td><td class="confluenceTd"><code>displayName, <code>contactType</code>&nbsp;</code></td></tr><tr><td class="confluenceTd">Adding Contacts from Directory</td><td class="confluenceTd">CLOUD</td><td class="confluenceTd"><code>contactId,</code> <code>contactType&nbsp;</code></td></tr></tbody></table>

  

**Contact**

This API accepts Contact object as a parameter. It consists of various attributes covered in the following table:

<table class="wrapped confluenceTable"><colgroup><col><col><col><col></colgroup><tbody><tr><th colspan="1" class="confluenceTh">Name</th><th colspan="1" class="confluenceTh">Description</th><th colspan="1" class="confluenceTh">Type</th><th colspan="1" class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">&nbsp;addressInfo</td><td class="confluenceTd">&nbsp;AddressInformation</td><td class="confluenceTd"><p><em><strong>Address Type { }</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">&nbsp;avatarURL</td><td class="confluenceTd">&nbsp;Avatar Url</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">&nbsp;avatarUrlDomain</td><td class="confluenceTd">&nbsp;Domain of Avatar Url</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">companyName</td><td class="confluenceTd">&nbsp;Company Name of Contact</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">&nbsp;contactId</td><td class="confluenceTd"><p>&nbsp;<code>contactId</code><span style="color: rgb(23,43,77);">&nbsp; of the person.</span></p><p><span style="color: rgb(23,43,77);">It is same as </span><code>userId</code><span style="color: rgb(23,43,77);">&nbsp; incase of a CLOUD contact.</span></p></td><td class="confluenceTd"><p><em><strong><span class="inline-comment-marker" data-ref="3e34b894-957e-4a97-9bba-5e3578b7895f">string</span></strong></em></p></td><td class="confluenceTd">Required only for <strong>CLOUD</strong></td></tr><tr><td class="confluenceTd">&nbsp;contactType</td><td class="confluenceTd"><p>&nbsp;Type of contact ( CUSTOM | CLOUD)</p><ol style="text-align: left;"><li><strong>CUSTOM</strong> - <span style="color: rgb(23,43,77);">contacts created by user manually</span></li><li><strong>CLOUD</strong> -<span style="color: rgb(23,43,77);">Directory Contacts of the user's organization.</span></li></ol></td><td class="confluenceTd"><p><strong><em>ContactType</em></strong></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh"><strong><em>CUSTOM</em></strong></th><th class="confluenceTh"><strong><em>CLOUD</em></strong></th></tr></tbody></table></div></td><td class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd">&nbsp;department</td><td class="confluenceTd">&nbsp;Department Name of Contact</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">&nbsp;displayName</td><td class="confluenceTd">&nbsp;Display name for group.</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">Required only for <strong><span class="inline-comment-marker" data-ref="fc3ccd27-84fd-4f78-aef5-adddaab5c414">CUSTOM</span></strong></td></tr><tr><td colspan="1" class="confluenceTd">&nbsp;emails</td><td colspan="1" class="confluenceTd">&nbsp;Email of the contact</td><td colspan="1" class="confluenceTd"><p><strong><em>&nbsp;[ ]</em></strong></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Values</th><th class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">type</td><td class="confluenceTd">string</td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">value</td><td class="confluenceTd">string</td><td class="confluenceTd">Yes</td></tr></tbody></table></div></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td class="confluenceTd">encryptionKeyUrl</td><td class="confluenceTd"><p><span style="color: rgb(0,51,102);">&nbsp;EncryptionKeyUrl for the content key to be used.</span></p></td><td class="confluenceTd"><p><strong><em>string</em></strong></p></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">firstName</td><td colspan="1" class="confluenceTd">&nbsp;First Name</td><td colspan="1" class="confluenceTd"><em><strong>string&nbsp;</strong></em></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">groups</td><td colspan="1" class="confluenceTd"><span style="color: rgb(23,43,77);">groupId's of the groups that the contact is part of.</span></td><td colspan="1" class="confluenceTd"><strong><em>string [ ]</em></strong></td><td colspan="1" class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd">kmsResourceObjectUrl</td><td class="confluenceTd">kmsResourceObjectUrl <span style="color: rgb(0,51,102);">for the content Object to be used</span></td><td class="confluenceTd"><p><em><strong>string&nbsp;</strong></em></p></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">lastName&nbsp;</td><td colspan="1" class="confluenceTd">Last name&nbsp;</td><td colspan="1" class="confluenceTd"><strong><em>string&nbsp;</em></strong></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">manager</td><td colspan="1" class="confluenceTd"><span style="color: rgb(23,43,77);">Name of contact's manager</span></td><td colspan="1" class="confluenceTd"><strong><em>string</em></strong></td><td colspan="1" class="confluenceTd">No</td></tr><tr><td class="confluenceTd">ownerId</td><td class="confluenceTd"><code>userId</code><span style="color: rgb(23,43,77);">&nbsp; of the user</span></td><td class="confluenceTd"><strong><em>string</em></strong></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">phoneNumbers</td><td class="confluenceTd">PhoneNumbers</td><td class="confluenceTd"><p><strong><em>&nbsp;[ ]</em></strong></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Values</th><th class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">type</td><td class="confluenceTd">string</td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">value</td><td class="confluenceTd">string</td><td class="confluenceTd">Yes</td></tr></tbody></table></div></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">primaryContactMethod</td><td class="confluenceTd"><span style="color: rgb(23,43,77);">Primary contact method as set by the contact/person</span></td><td class="confluenceTd"><strong><em>string</em></strong></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">sipAddresses</td><td class="confluenceTd">SipAddresses</td><td class="confluenceTd"><p><strong><em>&nbsp;[ ]</em></strong></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Values</th><th class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">type</td><td class="confluenceTd">string</td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">value</td><td class="confluenceTd">string</td><td class="confluenceTd">Yes</td></tr></tbody></table></div></td><td class="confluenceTd">No</td></tr><tr><td colspan="1" class="confluenceTd">title</td><td colspan="1" class="confluenceTd"><span style="color: rgb(23,43,77);">Job title of the person/contact.</span></td><td colspan="1" class="confluenceTd"><strong><em>string</em></strong></td><td colspan="1" class="confluenceTd">No</td></tr></tbody></table>

```javascript
// for CLOUD contact
const contactinfo = {
    contactId: "<UUID>",
  	contactType: "CLOUD",
}


// for CUSTOM
const contactinfo = {
    displayName: "John Doe",
 	contactType: "CUSTOM",
  	phoneNumber: [{
          type: 'work',
          value:'+1987987521',
        },]
}  

const contactCreatedResponse = await contacts.createContact(contactInfo);  
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><strong><span style="color: rgb(0,51,102);"><a href="#WebSDKWiki|Contacts-contactInfo">contactInfo&lt;Contact&gt;</a></span></strong></span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(0,51,102);"><strong><a href="#WebSDKWiki|Contacts-contactResponse">Promise&lt;ContactResponse&gt;</a></strong></span></p></td></tr></tbody></table>

An example of the response upon successful creation of contact.

```javascript
{
  "statusCode": 201,
  "data": {
    "contact": {
      "avatarURL": "",
      "displayName": "testuser1",
      "phoneNumbers": [
        {
          "type": "work",
          "value": "+1987987521"
        }
      ],
      "contactType": "CUSTOM",
      "encryptionKeyUrl": "kms://cisco.com/keys/ed180173-04ac-415f-8665-a9f0155f902f",
      "groups": [
        "1b2af605-de8a-469f-b5ba-9becdae8b67d"
      ],
      "schemas": "urn:cisco:codev:identity:contact:core:1.0",
      "contactId": "48db494a-f23a-42b3-88e7-830ee31db7ae"
    }
  },
  "message": "SUCCESS"
}
```

**Note** : If a `contact.group`   is not mentioned, the sdk will associate the contact with a default group: **Other contacts** 

## Delete Contact

This API  helps in deleting a contact for the user.

```javascript
   const contactId = "bd8c0601-e2d6-48ff-8559-72fec60131ad";
 
   const contactDeletedResponse = await contacts.deleteContact(contactId);  
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><span style="color: rgb(0,0,0);"><strong><span style="color: rgb(0,51,102);"><strong style="text-align: left;">contactId&lt;string&gt;&nbsp;</strong></span></strong></span></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(0,51,102);"><strong><a href="#WebSDKWiki|Contacts-contactResponse">Promise&lt;ContactResponse&gt;</a></strong></span></p></td></tr></tbody></table>

An example of the response upon successful deletion of contact.

```javascript
{
    statusCode: 204,
    data: {},
    message: SUCCESS,
};
```

# Contacts Group API

## Creating Contact Group

This API helps to create a contact group. A contact needs to be part of some group. Developer only needs to specify the groupName for basic usage. 

  

**Contact Group**

Once the contact group is created using createContactGroup API, contact group object would contain following attributes:

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th colspan="1" class="confluenceTh">Name</th><th colspan="1" class="confluenceTh">Description</th><th colspan="1" class="confluenceTh">Values</th></tr><tr><td class="confluenceTd">displayName</td><td class="confluenceTd">&nbsp;Display name for group</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td></tr><tr><td class="confluenceTd">encryptionKeyUrl</td><td class="confluenceTd"><p><span style="color: rgb(0,51,102);">EncryptionKeyUrl for the content key to be used</span></p></td><td class="confluenceTd"><p><strong><em>string</em></strong></p></td></tr><tr><td colspan="1" class="confluenceTd">groupId</td><td colspan="1" class="confluenceTd">groupId</td><td colspan="1" class="confluenceTd"><strong><em>string&nbsp;</em></strong></td></tr><tr><td class="confluenceTd">groupType</td><td class="confluenceTd">Group Type of contact ( NORMAL | EXTERNAL ).<br><p><span style="color: rgb(0,51,102);">Default is </span><em><strong>NORMAL</strong></em><span style="color: rgb(0,51,102);">.</span></p></td><td class="confluenceTd"><p><em><strong>GroupType</strong></em></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh"><em title="">NORMAL</em></th><th class="confluenceTh"><em title=""><strong>EXTERNAL</strong></em></th></tr></tbody></table></div></td></tr><tr><td colspan="1" class="confluenceTd">members</td><td colspan="1" class="confluenceTd"><code>contactId</code><span style="color: rgb(23,43,77);"> s of contacts that are part of the group.</span></td><td colspan="1" class="confluenceTd"><strong><em>string [ ]</em></strong></td></tr><tr><td colspan="1" class="confluenceTd">ownerId</td><td colspan="1" class="confluenceTd"><code>userId</code><span style="color: rgb(23,43,77);">&nbsp; of the user</span></td><td colspan="1" class="confluenceTd"><strong><em>string</em></strong></td></tr></tbody></table>

```javascript
  const contactGroupCreatedResponse = await contacts.createContactGroup(displayName);  
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p class="auto-cursor-target">options</p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th colspan="1" class="confluenceTh">Name</th><th colspan="1" class="confluenceTh">Description</th><th colspan="1" class="confluenceTh">Values</th><th colspan="1" class="confluenceTh">Required</th></tr><tr><td class="confluenceTd">&nbsp;displayName</td><td class="confluenceTd">&nbsp;Display name for group<br><br>&nbsp;</td><td class="confluenceTd"><p><em><strong>string</strong></em></p></td><td class="confluenceTd">Yes</td></tr><tr><td class="confluenceTd"><span class="inline-comment-marker" data-ref="1baf9fc1-b6f4-4df5-9a04-a30d1e3b9484">encryptionKeyUrl</span></td><td class="confluenceTd"><p><span style="color: rgb(0,51,102);">EncryptionKeyUrl for the content key to be used.</span></p></td><td class="confluenceTd"><p><strong><em>string</em></strong></p><p><br></p></td><td class="confluenceTd">No</td></tr><tr><td class="confluenceTd">groupType</td><td class="confluenceTd">&nbsp;Group Type of contact ( NORMAL | EXTERNAL ).<br><p><span style="color: rgb(0,51,102);">Default is </span><em><strong>NORMAL</strong></em><span style="color: rgb(0,51,102);">.</span></p></td><td class="confluenceTd"><p><em><strong>GroupType</strong></em></p><div class="table-wrap"><table class="wrapped confluenceTable"><tbody><tr><th class="confluenceTh"><em title="">NORMAL</em></th><th class="confluenceTh"><em title=""><strong>EXTERNAL</strong></em></th></tr></tbody></table></div></td><td class="confluenceTd">No</td></tr></tbody></table></div></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(0,51,102);"><strong><a href="#WebSDKWiki|Contacts-contactResponse">Promise&lt;ContactResponse&gt;</a></strong></span></p></td></tr></tbody></table>

An example of the response upon successful creation of contact group.

```javascript
{
    "statusCode": 201,
    "data": {
        "group": {
            "meta": {
                "created": "2023-09-05T08:27:32.651Z",
                "lastModified": "2023-09-05T08:27:32.651Z"
            },
            "groupId": "abf9ffd2-dab8-41c0-a28d-2c00426c5717",
            "groupType": "NORMAL",
            "ownerId": "a126d98a-6570-487b-87a5-933dd3e97539",
            "displayName": "testGRP",
            "encryptionKeyUrl": "kms://cisco.com/keys/ed180173-04ac-415f-8665-a9f0155f902f",
            "isMigration": false
        }
    },
    "message": "SUCCESS"
}
```

## Deleting Contact Group

This API helps in deleting a contact Group for the given groupId.

```javascript
const groupId ="5b92c76b-42e2-4fa6-b14b-90b8be6913b6";
  
const contactGroupDeletedResponse = await contacts.deleteContactGroup(groupId);  
```

<table class="relative-table wrapped confluenceTable" style="width: 56.4384%;"><colgroup><col style="width: 11.6618%;"><col style="width: 88.3382%;"></colgroup><tbody><tr><td class="highlight-#f4f5f7 confluenceTd" data-highlight-colour="#f4f5f7"><strong>Parameters</strong></td><td class="confluenceTd"><p><strong style="text-align: left;"><span style="color: rgb(0,51,102);">groupId&lt;string&gt;</span>&nbsp;</strong></p></td></tr><tr><td class="highlight-#f4f5f7 confluenceTd" colspan="1" data-highlight-colour="#f4f5f7"><strong>Returns</strong></td><td colspan="1" class="confluenceTd"><span style="color: rgb(0,51,102);"><strong><a href="#WebSDKWiki|Contacts-contactResponse">Promise&lt;ContactResponse&gt;</a></strong></span></td></tr></tbody></table>

An example of the response upon successful deletion of contact group.

```javascript
{
    statusCode: 204,
    data: {},
    message: SUCCESS,
};
```