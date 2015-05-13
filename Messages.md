Interact with Messages
--------------

Get messages 

````objective-c
[PWLPZoneMessageManager sharedManager].messages;
````

Fetch message

````objective-c
[[PWLPZoneMessageManager sharedManager] fetchMessageWithIdentifier:((LPUIAlertView*)alertView).messageId completion:^(PWLPZoneMessage *message, NSError *error) {
    if (message) {
        // Handle the message
    } else if (error) {
        // Handle the error
    }
}];
````

Read message

````objective-c
[[PWLPZoneMessageManager sharedManager] readMessage:message.identifier completion:^(NSError *error) {
    if (error) {
        // Handle the error
    }
}];
````

Delete message

````objective-c
[[PWLPZoneMessageManager sharedManager] deleteMessage:message.identifier completion:^(NSError *error) {
    if (error) {
        // Handle the error
    }
}];
````
