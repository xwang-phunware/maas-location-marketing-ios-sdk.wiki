Interact with Messages
--------------

In v3.x, you can directly get a shared message instance as the below:

````objective-c
[PWLPZoneMessageManager sharedManager];
````



Subscribe to Message Event Notification
--------------

In v3.x, it's easier to subscribe to message event by observing message notification. 

Example: [LPMessageListener](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.m)