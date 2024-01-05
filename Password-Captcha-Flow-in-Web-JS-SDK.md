- [Introduction](<#Introduction>)
- [Basic Flow](<#basic-flow>)
- [Error Identifiers](<#error-identifiers>)
  - [Verify Password Error Identifiers](<#verify-password-error-identifiers>)
  - [Verify Captcha Error Identifiers](<#verify-captcha-error-identifiers>)
- [Operational Flowchart](<#operational-flowchart>)

## Introduction 

This document outlines the comprehensive process for password and captcha flow. Refer to the Principal Operations and Operational Flowchart sections.

## Basic Flow

Password/Captcha Flow,

If the SDK configuration is as follows:

```js
meetings.experimental.enableUnifiedMeetings=true
```

SDK then utilizes the Webex API to obtain meeting details (rather than Locus) and Webex API returns an error code that says 403xxx and 423xxx 

Developers are shown the following error messages:

```js
Password required. Call fetchMeetingInfo() with password argument
```

or

```js
Captcha required. Call fetchMeetingInfo() with captchaInfo argument
```

or both, and then,

* The Developer has to provide a password/captcha and
* fetchMeetingInfo can be called again to retrieve the information


If there's a scheduled space meeting and you're neither a member nor invited, a password will be required.

Also, after several incorrect password attempts, a captcha will be required.

KS App URL - https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/


### A typical Captcha Response appears as follows:

Fetching captcha image and audio, also refreshing captcha URL

```js
{
"code": 423006,
"message": "PasswordOrHostKeyError too many time,please input captcha code",
"captchaID": "Captcha_8f7ecfce-541f-4f22-9ff7-a42d6a323336",
"verificationImageURL": "https://train.qa.webex.com/captchaservice/v1/captchas/Captcha_8f7ecfce-541f-4f22-9ff7-a42d6a323336/verificationCodeImage",
"verificationAudioURL": "https://train.qa.webex.com/captchaservice/v1/captchas/Captcha_8f7ecfce-541f-4f22-9ff7-a42d6a323336/verificationCodeAudio",
"refreshURL": "https://train.qa.webex.com/captchaservice/v1/captchas/refresh?siteurl=train&captchaID=Captcha_8f7ecfce-541f-4f22-9ff7-a42d6a323336"
}
```

## Error Identifiers

This doesn't encompass all error identifiers returned by the Webex API.

In the SDK code, we check for 403xxx and 423xxx without specifying all possible values since these can vary over time.

```js
const PASSWORD_ERROR_DEFAULT_MESSAGE = 'Password required. Call fetchMeetingInfo() with password argument'; 
const CAPTCHA_ERROR_DEFAULT_MESSAGE = 'Captcha required. Call fetchMeetingInfo() with captchaInfo argument'; 
const ADHOC_MEETING_DEFAULT_ERROR = 'Failed starting the adhoc meeting, Please contact support team ';
```

Code - [@webex/plugin-meetings/src/meeting-info/meeting-info-v2.js](https://github.com/webex/webex-js-sdk/blob/master/packages/%40webex/plugin-meetings/src/meeting-info/meeting-info-v2.js)


All the error identifiers mentioned below are returned when fetching meeting info and Webex API -

> The first in the Error table shows the error identifier and the message displayed to the developer.


### Verify Password Error Identifiers

Error Code | Error Message | Description
-- | -- | --
403036 | Meeting is not allow to access since require password or hostKey | Just asking for a password right now
403004 | Meeting is not allow to access since require password | if the user does not provide the password/pin as part of the joining
403028 | Meeting is not allow to access since password error | If the user provides an invalid or wrong password


### Verify Captcha Error Identifiers

```js
const CAPTCHA_ERROR_REQUIRES_PASSWORD_CODES = [423005, 423006];
```

Error Code | Error Message | Description
-- | -- | --
423006 | PasswordOrHostKeyError too many time,please input captcha code | If the user enters the wrong passwords (Reference - MeetingInfo Captcha case)
423001 | Too many requests access,please input captcha code | If the user provides an invalid or wrong password many times - Captcha Required
423005 | PasswordError too many time,please input captcha code | If the user provides an invalid or wrong password many times. password error more than three-time.


## Operational Flowchart

This encompasses the need for a Password and Captcha Flow in addition to captcha refresh.

![Password Captcha Flow](https://user-images.githubusercontent.com/3918217/179780542-9f52c442-360e-4a0b-955f-603ab28489c3.png)

## Knowledge Base / Recordings

Vidcast demo - https://app.vidcast.io/share/d3427f5e-c9ed-47e3-8730-a3983b0ac7a3

