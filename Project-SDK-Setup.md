Adopt CocoaPods
--------------

You don't have to copy the framework and import its dependency to your project, just need to add the following pod to your `Podfile` to use PWLocalpoint:
````
pod 'PWLocalpoint', :git => 'git@github.com:xwang-phunware/maas-location-marketing-ios-sdk.git'
````


Change Framework Name
--------------
Update `#import <Localpoint/Localpoint.h>`, use `#import <PWLocalpoint/PWLocalpoint.h>` instead.


Remove `stop` Method 
--------------

No need to stop location marketing service any more in your code, SDK will do it itself.
````objective-c
[[LPLocalpointService instance] stop];
````


Specify Configuration Explicitly
--------------

The configuration has to be explicitly specified although `LPAppId`, `LPBrand` and `LPServer` are already in the plist file:

````objective-c
[PWLPConfiguration useConfiguration:[PWLPConfiguration defaultConfiguration]];
````
