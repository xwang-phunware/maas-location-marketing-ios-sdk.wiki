Requirements
------------

- iOS 6.0 or greater
- Xcode 5 or greater



Installation
------------

The recommended way to use PWLocalpoint is via [CocoaPods](http://cocoapods.org). Add the following pod to your `Podfile` to use PWLocalpoint:
````
pod 'PWLocalpoint', :git => 'git@github.com:xwang-phunware/maas-location-marketing-ios-sdk.git'
````


Configuration
------------

- PWLocalpoint requires you to enable "Background Modes > Remote notifications" in the app Capabilities. 
![](https://raw.githubusercontent.com/phunware/maas-localpoint-ios-sdk/assets/images/lp_configuration.png)

- PWLocalpoint allows you configure the app as you want, the simplest way is to keep the configuration in the plist file like the below, you also can keep them in any other place and pass to SDK before you start.
![](https://raw.githubusercontent.com/phunware/maas-localpoint-ios-sdk/assets/images/plist_rows.png)
