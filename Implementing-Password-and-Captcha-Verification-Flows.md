- [Introduction](#Introduction)
- [Understanding the Basic Flow](#Understanding-the-Basic-Flow)
  - [Password and Captcha Verification Process](#Password-and-Captcha-Verification-Process)
  - [Example of a Captcha Response](#Example-of-a-Captcha-Response)
  - [Refreshing a Captcha](#refreshing-a-captcha)
- [Identifying Errors](#Identifying-Errors)
  - [Error Code Recognition](#Error-Code-Recognition)
  - [Password Error Identifiers](#password-error-identifiers)
  - [Captcha Error Identifiers](#captcha-error-identifiers)
- [Operational Flowchart](#operational-flowchart)

## Introduction 

This document provides a detailed guide on implementing password and captcha verification flows. For a visual understanding, refer to the Operational Flowchart section.

## Understanding the Basic Flow

### Password and Captcha Verification Process

When the SDK is configured as follows:

```js
meetings.experimental.enableUnifiedMeetings=true
```
the SDK leverages the Webex API to fetch meeting details. In cases where access is restricted, the Webex API returns specific error codes, such as 403xxx and 423xxx.

Developers will encounter error messages like:

```js
Password required. Call fetchMeetingInfo() with password argument
```

or

```js
Captcha required. Call fetchMeetingInfo() with captchaInfo argument
```

In response to these errors, developers need to:

1. Provide the correct password or captcha.
2. Call `fetchMeetingInfo` again to retrieve the meeting information.

Note: For scheduled space meetings where you're neither a member nor invited, a password prompt is standard. After multiple incorrect password attempts, captcha verification will be triggered.

For SDK reference and examples, visit the [Kitchen Sink](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/).


### Example of a Captcha Response

A typical captcha response includes fetching the captcha image and audio, as well as refreshing the captcha URL:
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

### Refreshing a Captcha

The `[refreshCaptcha](https://webex.github.io/webex-js-sdk/api/#meetingrefreshcaptcha)` function within a meeting object can be used to refresh the captcha currently presented to the user while challenging a join. If the refresh operation fails, the meeting remains with the old captcha properties.

## Identifying Errors

### Error Code Recognition

While the Webex API returns various error identifiers, our SDK primarily checks for 403xxx and 423xxx codes. These codes are indicative of password and captcha errors, respectively:

```js
const PASSWORD_ERROR_DEFAULT_MESSAGE = 'Password required. Call fetchMeetingInfo() with password argument'; 
const CAPTCHA_ERROR_DEFAULT_MESSAGE = 'Captcha required. Call fetchMeetingInfo() with captchaInfo argument'; 
const ADHOC_MEETING_DEFAULT_ERROR = 'Failed starting the adhoc meeting, Please contact support team ';
```

For detailed code implementation, refer to the source code at [Webex JS SDK](https://github.com/webex/webex-js-sdk/blob/master/packages/%40webex/plugin-meetings/src/meeting-info/meeting-info-v2.js)


### Password Error Identifiers

Error Code | Error Message | Description
-- | -- | --
403036 | Meeting is not allow to access since require password or hostKey | Access to the meeting is blocked without a password or host key.
403004 | Meeting is not allow to access since require password | Joining the meeting requires a password or PIN.
403028 | Meeting is not allow to access since password error | Access denied due to the provision of an incorrect password.


### Captcha Error Identifiers

Error Code | Error Message | Description
-- | -- | --
423006 | PasswordOrHostKeyError too many time,please input captcha code | Multiple incorrect password attempts necessitate captcha verification.
423001 | Too many requests access,please input captcha code | Excessive invalid access attempts trigger a captcha requirement.
423005 | PasswordError too many time,please input captcha code | Repeated password errors result in a prompt for captcha input.


## Operational Flowchart

The flowchart below illustrates the complete process for implementing the Password and Captcha Flow, including the captcha refresh mechanism.

![Password Captcha Flow](https://user-images.githubusercontent.com/3918217/179780542-9f52c442-360e-4a0b-955f-603ab28489c3.png)