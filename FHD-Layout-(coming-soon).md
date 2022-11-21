#  **_Coming Soon (WIP)_**

# Introduction 
This wiki explains the layout of remote videos in the SDK.

<img width="826" alt="image" src="https://user-images.githubusercontent.com/3918217/202979268-d86a543a-cd68-4a97-922d-bcde612a3776.png">

_Screenshot is added from our [Kitchen Sink app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/)._


# Layout

## API
To know about all the other APIs in the Webex JS SDK, please visit → [https://webex.github.io/webex-js-sdk/api/](https://webex.github.io/webex-js-sdk/api/)

Uses below API to change layout type for the current meeting for the specific participant/device only
```js
changeVideoLayout(layoutType, renderInfo = {})
 ```

## Layout Types
There are 5 layout types available in meetings, we can check that in our public [Kitchen Sink app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/). Types with screenshots are added below -

### Single
![image2022-10-11_16-8-50](https://user-images.githubusercontent.com/3918217/201982672-44b20242-e2f7-40c3-ac1d-7d5f6d9f1613.png)

### Equal 
<img width="768" alt="image2022-10-11_16-7-58" src="https://user-images.githubusercontent.com/3918217/201982733-a263930e-78f8-4beb-b58f-3cc07c2aadee.png">

### Active Presence
<img width="768" alt="image2022-10-11_16-8-34" src="https://user-images.githubusercontent.com/3918217/201982808-9d85ca70-8902-4287-9f3b-bbaf36ad2dc5.png">

### Prominent
<img width="765" alt="image2022-10-11_16-8-23" src="https://user-images.githubusercontent.com/3918217/201982863-95d0de1a-5a03-4fcf-9bf4-f59e39395916.png">

### One+N
<img width="766" alt="image2022-10-11_16-8-14" src="https://user-images.githubusercontent.com/3918217/201982982-05afbe38-12b5-4431-b4ab-285aba3ac349.png">

_Screenshots are added from our [Kitchen Sink app](https://webex.github.io/webex-js-sdk/samples/browser-plugin-meetings/)._

REMOTE_VIDEO_CONSTRAINTS 
```js
/**
 * Max frame sizes constraints based on h264 configs
 * https://en.wikipedia.org/wiki/Advanced_Video_Coding
 */
 
export const REMOTE_VIDEO_CONSTRAINTS = {
  MAX_FS: {
    [QUALITY_LEVELS.LOW]: 1620,
    [QUALITY_LEVELS.MEDIUM]: 3600,
    [QUALITY_LEVELS.HIGH]: 8192
  }
};
 ```

## Metrics

Resolution | layout type | Width | Height | Actual (Remote video) | Comments
-- | -- | -- | -- | -- | --
360p | 'Single' | 640 | 360 | 360p |  
360p | 'Equal' | 640 | 360 | 360p | 
360p | 'Prominent', 'One+N', & 'Active Presence' | 640 | 360 | 360p |  
480p | 'Single' | 640 | 480 | 1200p |  
480p | 'Equal' | 640 | 480 | 480p |  
480p | 'Prominent', 'One+N', & 'Active Presence' | 640 | 480 | 1200p |  
720p | 'Single' | 1280 | 720 | 1080p |  
720p | 'Equal' | 1280 | 720 | 720p |  
720p | 'Prominent', 'One+N', & 'Active Presence' | 1280 | 720 | 1080p |  
1080p | 'Single' | 1920 | 1080 | 1080p |  
1080p | 'Equal' | 1920 | 1080 | 1080p |  
1080p | 'Prominent', 'One+N', & 'Active Presence' | 1920 | 1080 | 1080p |  

For 'Equal' we get exact resolution (expected resolution) that is requested. (Whatever is set for height and width)
For 'Single', 'Prominent', 'One+N', & 'Active Presence' we always get close to 720p or more.

For 1080p, We have validation, If device doesn’t support, remote resolution will be set as 720p.

