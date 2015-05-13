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

The PWLocalpoint posts the corresponding notification once message received or modified, app developer create class can register to receive zone notifications like ([LPMessageListener.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.h) / [LPMessageListener.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPMessageListener.m)).

And start it like the below:
````objective-c
[messageListener startListening];
````



Message Deep Linking
--------------

Create a message deep linking handling class like ([MessageDeepLinkHandler.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDeepLinkHandler.h) / [MessageDeepLinkHandler.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDeepLinkHandler.m)). The only change you may need to make is the `pushMessageDetailViewControllerWithMessage` method in the class, the example shows how to open message detail view controller ([MessagesTableViewController.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessagesTableViewController.m) > [MessageDetailViewController.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Messages/MessageDetailViewController.m)) from the `UITabBarController`.

````objective-c
- (void)pushMessageDetailViewControllerWithMessage:(PWLPZoneMessage*)message {
    // Here is your code to open message detail view controller
}
````

Then add the following to the end of `application: didFinishLaunchingWithOptions:` method in your application delegate.m file:

````objective-c
[[MessageDeepLinkHandler new] process:launchOptions];
````

Then add the following to the end of `application: didReceiveLocalNotification:` method in your application delegate.m file:

````objective-c
[[MessageDeepLinkHandler new] process:notification];
````