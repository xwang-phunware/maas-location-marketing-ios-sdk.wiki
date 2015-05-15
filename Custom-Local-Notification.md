Make sure `PWLPLocalpointDelegate` was added in your application delegate (.h) file, then add the delegate method of `localpointShouldDisplayLocalNotification` to custom the local notifications in the delegate (.m) file. Here is an example to custom geo zone entry notification:

````objective-c
// Custom 'ENTRY' campaign local notification
- (BOOL)localpointShouldDisplayLocalNotification:(PWLPLocalNotification *)notification {
    // Here is an example to customize entry campaign message to add a string 'Welcome. ' at the front of notification title.
    if ([notification.message.campaignType.lowercaseString isEqualToString:PWLPZoneMessageGeofenceEntryCampaignType.lowercaseString]) {
        // Here we only custom the entry campaign
        notification.alertTitle = [@"Welcome. " stringByAppendingString:notification.alertTitle];
    }
    
    // *Important*, this notification will be sent only when it returns 'YES', it will be ingore if it returns 'NO'.
    return YES;
}
````