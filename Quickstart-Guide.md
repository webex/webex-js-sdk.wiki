Welcome to the Quick Start Guide for the Meetings module. This guide is designed to provide developers with a concise walkthrough to swiftly set up webex in their project and utilize the webex package. Let's dive in!

<ul>
<li><strong>How to include the SDK?</strong><br />
<ul>
<li>via NPM</li>
<li>via CDN</li></ul></li>
<li><strong>Initialize the SDK</strong>&nbsp;(API reference -&nbsp;<a class="external-link" href="https://webex.github.io/webex-js-sdk/api/#webexinit" title="Follow link">webex.init()</a>)
<ul>
<li>All available configuration attributes</li></ul></li></ul>
<h2>How to include the SDK?</h2>
<p>To install the latest stable version of the SDK we can use npm or cdn.</p>
<h3>via NPM</h3>
<p>We test against the <a href="https://github.com/nodejs/Release#release-schedule">Active LTS</a> (Long Term Support) version of Node.js and use <strong>npm@6</strong> to run <a href="https://docs.npmjs.com/getting-started/running-a-security-audit" rel="nofollow">security 
audits</a>.

```js
 yarn add webex
```

<h3><ac:inline-comment-marker ac:ref="38f072c5-1fd8-489a-9810-6d1430e5ea0b">via CDN</ac:inline-comment-marker></h3>
<p>We provide a built, minified version of the SDK, that includes <code>window.Webex</code>. You can access it via <a href="https://unpkg.com/" rel="nofollow">unpkg</a> or <a href="https://jsdelivr.com/" rel="nofollow">jsdelivr</a>.

```js
 <!-- unpkg -->
 <script crossorigin src="https://unpkg.com/webex/umd/webex.min.js"></script>
 <!-- jsdelivr -->
 <script crossorigin src="https://cdn.jsdelivr.net/npm/webex/umd/webex.min.js"></script>
```

<p><br /></p>
<p>If you're already using a bundler (like <a href="https://webpack.js.org/" rel="nofollow">Webpack</a> or <a href="https://rollupjs.org/" rel="nofollow">Rollup</a>) you can simply import/require the package and use the above snippet and assign the initialized <code>webex</code> variable to <code>window.webex</code>.</p>
<p>We also provide a meetings specific SDK via <a href="https://unpkg.com/" rel="nofollow">unpkg</a>. You can access it by the following code.

```js
 <!-- unpkg -->
 <script crossorigin src="https://unpkg.com/webex/umd/meetings.min.js"></script>
```

<h2>Initialize the SDK</h2>
<p>To use the SDK, you will need Cisco Webex credentials. If you do not already have a Cisco Webex account, visit <a href="https://developer.webex.com/" rel="nofollow">Cisco Webex for Developers</a> to create your account and retrieve your <strong><em>access token</em></strong>.</p>
<p>To create a new Webex instance.

```js
const webex = Webex.init({
    credentials: {  
       access_token: `<AUTHORIZATION/BOT TOKEN>`
    }
});

```
<p>Room Creation or Meeting Creation can happen only when the Webex is ready. See <a href="https://webex.github.io/webex-js-sdk/" rel="nofollow">the detailed docs</a> for more usage examples.</p>

```js
const Webex = import(`webex`);
const webex = Webex.init({
  credentials: {
    access_token: <your webex access token>
  }
});
 
//Handler for ready event
webex.once('ready', () => {
    console.log('Authentication#initWebex() :: Webex Ready');
  });
 
// Create a room with the title "My First Room"
// Add Alice and Bob to the room
// Send a **Hi Everyone** message to the room
webex.rooms.create({ title: `My First Room` }).then(room => {
  return Promise.all([
    webex.memberships.create({
      roomId: room.id,
      personEmail: `alice@example.com`
    }),
    webex.memberships.create({
      roomId: room.id,
      personEmail: `bob@example.com`
    })
  ]).then(() =>
    webex.messages.create({
      markdown: `**Hi Everyone**`,
      roomId: room.id
    })
  );
});
```
<p><br /></p>
<p>Following are the various <strong>configuration attributes</strong> for the Webex object.</p>

<h3>Default Attributes</h3>
<table class="relative-table" style="width: 99.7207%;">
  <colgroup>
    <col style="width: 4.41486%;"/>
    <col style="width: 16.1177%;"/>
    <col style="width: 43.5179%;"/>
    <col style="width: 14.9965%;"/>
    <col style="width: 11.0021%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>S.no</th>
      <th>Attribute</th>
      <th>Description</th>
      <th>Data type</th>
      <th>Default attribute?</th>
    </tr>
    <tr>
      <td colspan="1">1.</td>
      <td colspan="1">credentials</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">Object</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td>1.a</td>
      <td>access_token</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>1.b</td>
      <td>clientType</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td colspan="1">2.</td>
      <td colspan="1">device</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">Object</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td colspan="1">2.a</td>
      <td colspan="1">validateDomains</td>
      <td colspan="1">Validate domains against the allowed domains</td>
      <td colspan="1">Boolean</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td colspan="1">2.b</td>
      <td colspan="1">allowedDomins</td>
      <td colspan="1">The allowed domains to validate domains against</td>
      <td colspan="1">String[]</td>
      <td colspan="1">No</td>
    </tr>
    <tr>
      <td>2.c</td>
      <td>ephemeral</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td colspan="1">3.</td>
      <td colspan="1">storage</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">Object</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td colspan="1">3.a</td>
      <td colspan="1">boundedAdapter</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">StorageAdapterLocalStorage</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td colspan="1">3.b</td>
      <td colspan="1">unboundedAdapter</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">LocalForageStoreAdapter</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td colspan="1">4.</td>
      <td colspan="1">hydra</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">String</td>
      <td colspan="1">Yes</td>
    </tr>
    <tr>
      <td>4.</td>
      <td>hydraServiceUrl</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>
<p>
  <br/>
</p>
<h3>Credentials</h3>
<table class="relative-table" style="width: 100.0%;">
  <colgroup>
    <col style="width: 4.26159%;"/>
    <col style="width: 15.4973%;"/>
    <col style="width: 43.7363%;"/>
    <col style="width: 14.5819%;"/>
    <col style="width: 12.0079%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>S.no</th>
      <th>Attribute</th>
      <th>Description</th>
      <th>Data type</th>
      <th>Default attribute?</th>
    </tr>
    <tr>
      <td>1.</td>
      <td>access_token</td>
      <td>Webex access token to access the API.</td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>clientType</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>3.</td>
      <td>client_id</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>4.</td>
      <td>client_secret</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>5.</td>
      <td>scope</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>6.</td>
      <td>redirect_uri</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>No</td>
    </tr>
  </tbody>
</table>
<h3 class="auto-cursor-target">Storage</h3>
<table class="relative-table" style="width: 100.0%;">
  <colgroup>
    <col style="width: 4.46308%;"/>
    <col style="width: 15.594%;"/>
    <col style="width: 42.2968%;"/>
    <col style="width: 14.7717%;"/>
    <col style="width: 12.5775%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>S.no</th>
      <th>Attribute</th>
      <th>Description</th>
      <th>Data type</th>
      <th>Default attribute?</th>
    </tr>
    <tr>
      <td>1.</td>
      <td>boundedAdapter</td>
      <td>
        <br/>
      </td>
      <td>StorageAdapterLocalStorage</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>unboundedAdapter</td>
      <td>
        <br/>
      </td>
      <td>LocalForageStoreAdapter</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>
<h3>Meetings</h3>
<table class="relative-table" style="width: 100.0%;">
  <colgroup>
    <col style="width: 3.7037%;"/>
    <col style="width: 16.0971%;"/>
    <col style="width: 43.246%;"/>
    <col style="width: 13.4906%;"/>
    <col style="width: 13.2215%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>S.no</th>
      <th>Attribute</th>
      <th>Description</th>
      <th>Data type</th>
      <th>Default attribute?</th>
    </tr>
    <tr>
      <td>1.</td>
      <td>mediaSettings</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>1.a</td>
      <td>pstn</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>reconnection</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>2.a</td>
      <td>enabled</td>
      <td>Flag- set to allow reconnection</td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>2.b</td>
      <td>autoRejoin</td>
      <td>Flag- set to allow rejoin once connects is restored</td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>3.</td>
      <td>metrics</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>3.a</td>
      <td>clientName</td>
      <td>Change to your client name else data will be muddled you do not need a specific format, and you do not need to register it</td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>3.b</td>
      <td>clientType</td>
      <td>
        <br/>
      </td>
      <td>String</td>
      <td>No</td>
    </tr>
    <tr>
      <td>4.</td>
      <td>logging</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>4.a</td>
      <td>enable</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>4.b</td>
      <td>verboseEvents</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>5.</td>
      <td>resolution</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>5.a</td>
      <td>maxWidth</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>5.b</td>
      <td>maxHeight</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>5.c</td>
      <td>idealWidth</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>5.d</td>
      <td>idealHeight</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>6.</td>
      <td>screenResolution</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>6.a</td>
      <td>maxWidth</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>6.b</td>
      <td>maxHeight</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>6.c</td>
      <td>idealWidth</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>6.d</td>
      <td>idealHeight</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>7.</td>
      <td>bandwidth</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>7.a</td>
      <td>audio</td>
      <td>Maximum bandwidth value for audio</td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>7.b</td>
      <td>video</td>
      <td>Maximum bandwidth value for video, doesn't depend on the video resolution set</td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>7.c</td>
      <td>startBitrate</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>8.</td>
      <td>videoShareFrameRate</td>
      <td>
        <br/>
      </td>
      <td>Int</td>
      <td>No</td>
    </tr>
    <tr>
      <td>9.</td>
      <td>aspectRatio</td>
      <td>
        <br/>
      </td>
      <td>Float</td>
      <td>No</td>
    </tr>
    <tr>
      <td>10.</td>
      <td>autoUploadLogs</td>
      <td>When enabled, as calls are ended, it will upload the SDK logs and correlate them</td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>11.</td>
      <td>enableRtx</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>12.</td>
      <td>receiveTranscription</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>13.</td>
      <td>enableExtMap</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>14.</td>
      <td>experimental</td>
      <td>
        <br/>
      </td>
      <td>Object</td>
      <td>No</td>
    </tr>
    <tr>
      <td>14.a</td>
      <td>enableMeduaNegotiatedEvent</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>14.b</td>
      <td>enableUnifiedMeeting</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>14.c</td>
      <td>enableAdhocMeetings</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td>14.d</td>
      <td>enableTurnDiscovery</td>
      <td>
        <br/>
      </td>
      <td>Boolean</td>
      <td>No</td>
    </tr>
    <tr>
      <td colspan="1">15.</td>
      <td colspan="1">degradationPreferences</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">Object</td>
      <td colspan="1">No</td>
    </tr>
    <tr>
      <td colspan="1">15.a</td>
      <td colspan="1">maxMacroblocksLimit</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">Int</td>
      <td colspan="1">No</td>
    </tr>
  </tbody>
</table>
<h3 class="auto-cursor-target">Other Attributes</h3>
<table class="relative-table" style="width: 99.9302%;">
  <colgroup>
    <col style="width: 4.1958%;"/>
    <col style="width: 15.035%;"/>
    <col style="width: 43.8462%;"/>
    <col style="width: 13.7762%;"/>
    <col style="width: 13.0769%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>S.no</th>
      <th>Attribute</th>
      <th>Description</th>
      <th colspan="1">Data type</th>
      <th>Default attribute?</th>
    </tr>
    <tr>
      <td>1.</td>
      <td>appPlatform</td>
      <td>
        <br/>
      </td>
      <td colspan="1">String</td>
      <td>No</td>
    </tr>
    <tr>
      <td colspan="1">2.</td>
      <td colspan="1">appVersion</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">String</td>
      <td colspan="1">No</td>
    </tr>
    <tr>
      <td colspan="1">3.</td>
      <td colspan="1">fedRamp</td>
      <td colspan="1">To enable FedRamp Environment</td>
      <td colspan="1">Boolean</td>
      <td colspan="1">No</td>
    </tr>
    <tr>
      <td colspan="1">4</td>
      <td colspan="1">appName</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">String</td>
      <td colspan="1">No</td>
    </tr>
    <tr>
      <td colspan="1">5.</td>
      <td colspan="1">override</td>
      <td colspan="1">service that have persistent host, typically for testing.</td>
      <td colspan="1">Object</td>
      <td colspan="1">No</td>
    </tr>
    <tr>
      <td colspan="1">5.a</td>
      <td colspan="1">serviceName</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">String</td>
      <td colspan="1">No</td>
    </tr>
  </tbody>
</table>

<p class="auto-cursor-target"><br /></p>
<p class="auto-cursor-target"><br /></p>
<p class="auto-cursor-target">Example object:</p>

```js
{
  appPlatform: 'testClient',
  fedramp: true,
  credentials: {
    access_token: 'your_webex_access_token',
    clientType: 'confidential',
    client_id: 'id',
    client_secret: 'secret',
    scope: 'spark:all spark:kms',
    redirect_uri,
  },
  logger: {
    level: 'debug',
    historyLength: 1000,
  },
  appName: 'sdk-samples',
  storage: {
    boundedAdapter: new StorageAdapterLocalStorage('webex'),
    unboundedAdapter: new LocalForageStoreAdapter('web-client-internal'),
  },
  override: {
    serviceName: 'https://api.service.com/v1',
  },
  meetings: {
    mediaSettings: {
      pstn: false,
    },
    reconnection: {
      enabled: false,
      autoRejoin: true,
    },
    metrics: {
      clientName: 'WEBEX_JS_SDK',
      clientType: 'WEBEX_SDK',
    },
    logging: {
      enable: true,
      verboseEvents: true,
    },
    resolution: {
      maxWidth: 1280,
      maxHeight: 720,
      idealWidth: 1280,
      idealHeight: 720,
    },
    screenResolution: {
      maxWidth: 1920,
      maxHeight: 1080,
      idealWidth: 1920,
      idealHeight: 1080,
    },
    bandwidth: {
      audio: 64000,
      video: 4000000,
      startBitrate: 2000,
    },
    videoShareFrameRate: 30,
    aspectRatio: 1.7695852534562213,
    autoUploadLogs: true,
    enableRtx: true,
    receiveTranscription: false,
    enableExtmap: false,
    experimental: {
      enableMediaNegotiatedEvent: false,
      enableUnifiedMeetings: false,
      enableAdhocMeetings: false,
      enableTurnDiscovery: true,
    },
  },
};
```

<p><br /></p>
<p>Using a proxy agent to open a WebSocket connection. For consumers who are not using the SDK via the browser it may be necessary to configure a proxy agent in order to connect with Mercury and open a WebSocket in a proxy environment. This can be done by configuring an agent as part of a DefaultMercuryOptions config object as shown below. The agent object will then be injected into the SDK and used in the Mercury plugin during WebSocket construction as an option property, allowing a connection to be established via the specified proxy URL.</p>

```js
const webex = require(`webex`);
const HttpsProxyAgent = require('https-proxy-agent');
 
let httpsProxyAgent = new HttpsProxyAgent(url.parse(proxyUrl));
 
webex.init({
  config: {
    defaultMercuryOptions: {
      agent: httpsProxyAgent,
    },
  },
});
```

<h2 class="auto-cursor-target">Useful links:</h2>
<ul>
<li class="auto-cursor-target"><a href="https://webex.github.io/webex-js-sdk/api/#webexinit">https://webex.github.io/webex-js-sdk/api/#webexinit</a> - Web SDK API doc.</li>
<li class="auto-cursor-target"><a href="https://developer.webex.com/docs/sdks/browser">https://developer.webex.com/docs/sdks/browser</a> - Basic guide to add Webex features to your web apps</li>
<li class="auto-cursor-target"><a href="https://developer.webex.com/docs/getting-started">https://developer.webex.com/docs/getting-started</a> - Webex access token</li>
<li class="auto-cursor-target"><a href="https://developer.webex.com/docs/bots"><ac:inline-comment-marker ac:ref="c92428f6-9000-4069-9a62-c4513ff198ac">https://developer.webex.com/docs/bots</ac:inline-comment-marker></a><ac:inline-comment-marker ac:ref="c92428f6-9000-4069-9a62-c4513ff198ac"> - To create a bot</ac:inline-comment-marker></li></ul>
<p class="auto-cursor-target"><br /></p>
<p class="auto-cursor-target"><br /></p>