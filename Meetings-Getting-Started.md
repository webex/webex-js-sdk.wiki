# Meetings Getting Started

## Introduction 
[Meetings Overview](https://developer.webex.com/docs/meetings) 

[TODO] Intro on payload and response

**Dev portal - how to create integration**

  - Integrations are how you request permission to invoke the Webex REST API on behalf of another Webex user.
  - Go to the [Webex Developer Portal](https://developer.webex.com/my-apps).
  - This step requires a developer to create a developer account. This step is necessary to create an application with a specific scope, and in return, you get back ClientID and ClientSecret.
  - For more information, visit [Webex Integrations Documentation](https://developer.webex.com/docs/integrations).
  - Create a new integration [here](https://developer.webex.com/my-apps/new/integration).


**Guest issues app creation**

  - Go to the [Webex Developer Portal](https://developer.webex.com/my-apps).
  - Create a new [guest issuer](https://developer.webex.com/my-apps/new/guest-issuer).


**Oauth**

- For information on getting an access token, refer to [this documentation](https://developer.webex.com/docs/integrations#getting-an-access-token).

* client app creation and initialize the Webex SDK


**Client app creation and initialize the Webex SDK**
  - Create the app or web page and follow the [Webex Web SDK Importing and Initializing Guide](https://github.com/webex/webex-js-sdk/wiki/Importing-and-Initializing-the-Web-SDK).


## Test Cases

1) **Create a USM meeting**
* USM meeting - https://github.com/webex/webex-js-sdk/wiki/Unified-Space-Meetings-(USM)

* Space creation from the dev portal hydra room Id -
[developer portal](https://developer.webex.com/)

Generate the access token from [here](https://developer.webex.com/docs/getting-started#personal-access-tokens)

Make sure you're [signed in](https://developer.webex.com/login) to the Developer Portal.

[Create a Webex space and invite people](https://developer.webex.com/docs/api/v1/rooms)

Every room/space is associated with room Id - "id": "Y2lzY29zcGFyazovL3VzL1JPT00vMDJiZTk0YTAtYzcwZC0xMWVkLWJiOWYtMGRiYjQ2ODVlOTEx" -


A typical room object would look like below JSON,

```
{
        "id": "Y2lzY29zcGFyazovL3VzL1JPT00vYzVlNjgxODAtMDkxMy0xMWVkLWFmZjQtYTc5YzYwNWU1MEKl",
        "title": "Ask Web SDK",
        "type": "group",
        "isLocked": false,
        "lastActivity": "2022-08-25T07:30:18.466Z",
        "creatorId": "Y2lzY29zcGFyazovL3VzL1BFT1BMRS8zNDRlYTE4My05ZDVkLTRlNzctYWVkMi1jNGYwMDRhZmR6NUV",
        "created": "2022-07-21T16:40:04.760Z",
        "ownerId": "Y2lzY29zcGFyazovL3VzL09SR0FOSVpBVElPTi8xZWI2NWZkZi05NjQzLTQxN2YtOTk3NC1hZDcyY2FlMGVyNHZ",
        "isPublic": false
}
```

In this, the id field is the Room ID / Hydra ID. This room ID can be used to create a meeting as mentioned below


* how the license works for space meeting or webex meeting link [here]
[TODO] Finf the link for this

* talk about meetings API, ad-hoc meetings and scheduled meeting in a space -> get back meeting information
    1. if using guest to guest please call the service app before making /meetings API call 
* Guests who are joining after the meeting starts in a space
* go to step 3


2) creating a plain webex meeting 

   1. link to the webex meeting intro and licence 

   2. Service app creation

Got to the https://developer.webex.com/my-apps

Create a new service app - https://developer.webex.com/my-apps/new/service-app

Provide name, description, scopes and all the required options and submit -

<img width="733" alt="image" src="https://github.com/webex/webex-js-sdk/assets/3918217/c6ba655f-7f43-458a-ba81-9a4895fafdd2">

The developer will get the client ID and secrets.

Authorize service app - by org admin You need to get the service app approved from admin.cisco.com (once app is approved, we got the machine account)

hereafter go to https://developer.webex.com/docs/service-app

generate access token - In the org authorization copy the secret and generate the access token 

![image](https://github.com/webex/webex-js-sdk/assets/3918217/a51f6cd0-462d-40db-b5c9-eceb50175398)

there's an access token for the user, and this user is of machine type, which is a machine account.


   3. how to use the /meetings API

3)  creating a meeting using the meeting id/sipaddress, meeting link etc.

