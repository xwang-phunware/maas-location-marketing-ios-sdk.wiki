CocoaPods in 3.x
--------------

You don't have to copy the framework and import its dependency to your project, just need to add the following pod to your `Podfile` to use PWLocalpoint:
````
pod 'PWLocalpoint', :git => 'git@github.com:xwang-phunware/maas-location-marketing-ios-sdk.git'
````


Package name changes
--------------
Replace all `#import <Localpoint/Localpoint.h>` with `#import <PWLocalpoint/PWLocalpoint.h>` in your project.


No need to stop service in 3.x
--------------

LM SDK v3.x detect the current state of application and stop it whenever possible.


