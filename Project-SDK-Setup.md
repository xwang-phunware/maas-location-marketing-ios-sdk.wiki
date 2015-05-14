Adopt CocoaPods
--------------

You don't have to copy the framework and import its dependency to your project, just need to add the following pod to your `Podfile` to use PWLocalpoint:
````
pod 'PWLocalpoint', :git => 'git@github.com:xwang-phunware/maas-location-marketing-ios-sdk.git'
````


Change Package Name
--------------
Replace all `#import <Localpoint/Localpoint.h>` with `#import <PWLocalpoint/PWLocalpoint.h>` in your project.


Remove **stop** Method 
--------------

LM SDK v3.x detect the current state of application and stop it whenever possible.


Specify Configuration Explicitly
--------------

You have to specify the configuration explicitly although you configuring them in the plist file:

````objective-c
[PWLPConfiguration useConfiguration:[PWLPConfiguration defaultConfiguration]];
````


