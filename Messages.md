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

Create UIAlert helper class ([LPUIAlertView.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Deep%20Linking/PWLMSample/Utils/LPUIAlertView.h) / [LPUIAlertView.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Deep%20Linking/PWLMSample/Utils/LPUIAlertView.m)).

Add the following method in the application delegate.m to open message detail view controller where there is message arrived. **Here is an example that messages in a `UITabBarController`, please update it appropriately according your project**.  
````objective-c
// LM Step 1.5.2(Optional): Message Deep Linking
// Find the message detail view controller and display message detail
- (void)pushMessageDetailViewControllerWithMessage:(PWLPZoneMessage*)message {
    // Try to get message detail view controller from story board
    UIStoryboard *storyboard = [UIStoryboard storyboardWithName:PWMainStoryBoardName bundle:nil];
    MessageDetailViewController *messageDetailController = [storyboard instantiateViewControllerWithIdentifier:MessageDetailViewControllerIdentifier];
    // Set the message to display in the message detail view controller
    messageDetailController.message = message;
    
    // Find the message list view controller in the tabbar
    UITabBarController *tabBar = (UITabBarController *)self.window.rootViewController;
    NSInteger indexOfController = 0;
    for (UIViewController *controller in tabBar.viewControllers) {
        UIViewController *tabRootController = nil;
        UIViewController *tabVisibleController = nil;
        if ([controller isKindOfClass:[UINavigationController class]]) {
            tabRootController = [(UINavigationController*)controller viewControllers].firstObject;
            tabVisibleController = [(UINavigationController*)controller visibleViewController];
        } else {
            tabRootController = controller;
            tabVisibleController = controller;
        }
        
        // Check every visible view controller to find message list/detail view controller
        if ([tabRootController isKindOfClass:[MessagesTableViewController class]]) {
            if ([tabVisibleController isKindOfClass:[MessageDetailViewController class]]) {
                // It's message detail view controller, it's to reload it with the current message
                tabBar.selectedIndex = indexOfController;
                ((MessageDetailViewController*)tabVisibleController).message = message;
                [tabVisibleController viewDidLoad];
            } else {
                // It's message list view controller, it's to `push` a message detail view controller
                tabBar.selectedIndex = indexOfController;
                [(UINavigationController *)tabBar.selectedViewController pushViewController:messageDetailController animated:YES];
            }
        }
        
        indexOfController ++;
    }
}
````

Add the method in the application delegate.m to handle message deep linking:
````objective-c
// LM Step 1.5.1(Optional): Message Deep Linking
// Check if there is deep link message identifier in the user info
- (void)handleMessageDeepLink:(NSDictionary*)userInfo {
    // Get message identifier from the userInfo dictionary
    NSString *messageId = [[PWLPZoneMessageManager sharedManager] parseMessageIdentifier:userInfo];
    
    if (!messageId) {
        // No message to deep link
        return;
    }
    
    // Start to display loading indicator
    [PubUtils showLoading];
    
    [[PWLPZoneMessageManager sharedManager] fetchMessageWithIdentifier:messageId completion:^(PWLPZoneMessage *message, NSError *error) {
        dispatch_async(dispatch_get_main_queue(), ^{
            // Stop displaying loading indicator
            [PubUtils dismissLoading];
            
            if (message) {
                // Go to display the specific message in message detail view controller
                [self pushMessageDetailViewControllerWithMessage:message];
            } else if (error) {
                // To do something to handle the error.
                [PubUtils displayError:error];
            }
        });
    }];
}
````

Handle deep linking message from location notification:

````objective-c
- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification {
    // LM Step 5.0(Optional):
    // Display local notification as UIAlert when the app is running in foreground
    if ([UIApplication sharedApplication].applicationState != UIApplicationStateBackground) {
        NSString *title = nil;
        NSString *body = nil;
        if ([notification respondsToSelector:@selector(alertTitle)]) {
            // It's for iOS 8.2+
            title = notification.alertTitle;
            body = notification.alertBody;
        } else {
            body = notification.alertBody;
        }
        
        // Prepare the buttons on Alert view
        NSString *cancelButton = nil;
        NSString *viewButton = nil;
        NSString *messageId = [[PWLPZoneMessageManager sharedManager] parseMessageIdentifier:notification.userInfo];
        if (messageId) {
            // Display 'OK' and 'View' button on the alert view if there is message related
            cancelButton = @"OK";
            viewButton = @"View";
        } else {
            // Or else just display an 'OK' button
            cancelButton = @"OK";
            viewButton = nil;
        }
        
        // Use the customized 'UIAlertView' that it's easy to pass the message ID
        LPUIAlertView *alert = [[LPUIAlertView alloc] initWithTitle:title
                                                            message:body
                                                           delegate:self
                                                  cancelButtonTitle:cancelButton
                                                  otherButtonTitles:viewButton, nil];
        alert.messageId = messageId;
        
        [alert show];
    } else {
        [self handleMessageDeepLink:notification.userInfo];
    }
}
````

Handle deep linking message from `application: didFinishLaunchingWithOptions` like the below:

````objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    // LM Step 1.0(Required):
    // Set a explicit configuration for LM
    [PWLPConfiguration useConfiguration:[PWLPConfiguration defaultConfiguration]];
    
    // LM Step 1.1(Required):
    // Start the service
    [PWLocalpoint startWithZoneManagers:@[[LPCustomGeoZoneManager sharedManager]]];
    
    // LM Step 1.2(Required):
    // Notify LM the app finishes launching
    [PWLocalpoint didFinishLaunchingWithOptions:launchOptions];
    
    // LM Step 1.5.0(Optional):
    // Handle message deep link
    [self handleMessageDeepLink:launchOptions];
    
    return YES;
}
````

Handle deep linking message from custom UIAlert like the below:
````objective-c
// LM Step 5.1(Optional):
// Handle the local notification by youself
- (void)alertView:(UIAlertView *)alertView clickedButtonAtIndex:(NSInteger)buttonIndex {
    if ([alertView isKindOfClass:[LPUIAlertView class]]) {
        // It's only handle the customized 'LPUIAlertView'
        if (buttonIndex == 1) {
            [[PWLPZoneMessageManager sharedManager] fetchMessageWithIdentifier:((LPUIAlertView*)alertView).messageId completion:^(PWLPZoneMessage *message, NSError *error) {
                dispatch_async(dispatch_get_main_queue(), ^{
                    if (message) {
                        // Show message detail in message detail view controller
                        [self pushMessageDetailViewControllerWithMessage:message];
                    } else if (error) {
                        // Hand the error by youself
                        [PubUtils displayError:error];
                    }
                });
            }];
        }
    }
}
````