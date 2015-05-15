Interact with Messages
--------------

Get messages 

````objective-c
[PWLPZoneMessageManager sharedManager].messages;
````

Fetch message

````objective-c
[[PWLPZoneMessageManager sharedManager] fetchMessageWithIdentifier:messageId completion:^(PWLPZoneMessage *message, NSError *error) {
    if (message) {
        // Handle the message
    } else if (error) {
        // Handle the error
    }
}];
````

Read message

````objective-c
[[PWLPZoneMessageManager sharedManager] readMessage:messageId completion:^(NSError *error) {
    if (error) {
        // Handle the error
    }
}];
````

Delete message

````objective-c
[[PWLPZoneMessageManager sharedManager] deleteMessage:messageId completion:^(NSError *error) {
    if (error) {
        // Handle the error
    }
}];
````




Subscribe to Message Events
--------------

The PWLocalpoint SDK posts the corresponding notification when message is received or modified, the ([LPMessageListener.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.h) / [LPMessageListener.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.m)) is an example class of observing message notifications.



Message Deep Linking
--------------

Message deep linking can be triggered by tapping the notification from notification tray or an prompted alert when the app is running in foreground.

We have an example to handle all of those, you just need to copy the sample class ([MessageDeepLinkHandler.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDeepLinkHandler.h) / [MessageDeepLinkHandler.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDeepLinkHandler.m)) to your project, and then update it accordingly, we strongly recommend you double check or re-implement the method `pushMessageDetailViewControllerWithMessage`: 

````objective-c
- (void)pushMessageDetailViewControllerWithMessage:(PWLPZoneMessage*)message {
    // Keep the sample implementation or re-implementation it here.
}
````

Create a property of `MessageDeepLinkHandler` in your application delegate (.h/m) file:

````objective-c
@property (nonatomic, strong) MessageDeepLinkHandler *deepLinkHandler;
````

Add the following to `application: didFinishLaunchingWithOptions:` method in your application delegate (.m) file:

````objective-c
self.deepLinkHandler = [MessageDeepLinkHandler new];
[self.deepLinkHandler process:launchOptions];
````

Add the following to `application: didReceiveLocalNotification:` method in your application delegate (.m) file:

````objective-c
[self.deepLinkHandler process:notification];
````