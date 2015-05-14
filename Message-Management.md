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

The PWLocalpoint posts the corresponding notification when message is received or modified. 

And ([LPMessageListener.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.h) / [LPMessageListener.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.m)) is an example to observe the message notifications, the below is to start it:

````objective-c
[messageListener startListening];
````



Message Deep Linking
--------------

Copy the message deep linking handler class ([MessageDeepLinkHandler.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDeepLinkHandler.h) / [MessageDeepLinkHandler.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDeepLinkHandler.m)) to your project, then check and update `pushMessageDetailViewControllerWithMessage` method appropriately. 

````objective-c
- (void)pushMessageDetailViewControllerWithMessage:(PWLPZoneMessage*)message {
    // Here is your code to open message detail view controller
}
````

Create a property of `MessageDeepLinkHandler` in your application delegate.m file:

````objective-c
@interface AppDelegate ()

@property (nonatomic, strong) MessageDeepLinkHandler *deepLinkHandler;

@end

````obj

Add the following to `application: didFinishLaunchingWithOptions:` method in your application delegate.m file:

````objective-c
self.deepLinkHandler = [MessageDeepLinkHandler new];
[self.deepLinkHandler process:launchOptions];
````

Add the following to `application: didReceiveLocalNotification:` method in your application delegate.m file:

````objective-c
[self.deepLinkHandler process:notification];
````