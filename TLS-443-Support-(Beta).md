Currently the meetings either use the UDP 5004, UDP 9000 and TCP 5004 but some of the customer might have blocked those ports, we will need be fall back to TLS 443 which is open on customers network by default Currently SDK have added a new feature toggle on the SDk to enable TLS 443 based on the customer need 

If the developers know that the customer could be in a restricted network, they will need to enable 

Ask developer support team to enable TLS 443 for their webex site ([devsupport@webex.com](mailto:devsupport@webex.com)). NOTE: this is only for beta release 

enable the SDK toggle to enable TLS 443 connection check before the meeting is connected 

 ```
    meetings: {
      experimental: {
        ...
        enableTurnDiscovery: true,
      }
    },
```
 

NOTE: This is still a Beta feature, you will not need to pass this config when the feature is available for everyone