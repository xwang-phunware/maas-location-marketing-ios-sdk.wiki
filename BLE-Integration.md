Keep a reference with *LPProximityZoneManager*
--------------

You need to start PWLocalpoint service with your specified `LPProximityZoneManager` and keep a reference for interacting with it. Here is example for creating a singleton PWLPCustomProximityZoneManager ([PWLPCustomProximityZoneManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Listeners/LPCustomProximityZoneManager.h) / [PWLPCustomProximityZoneManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Listeners/LPCustomProximityZoneManager.m)).

Then you can start with it in the `application: didFinishLaunchingWithOptions:` of application delegate (.m) file.
````objective-c
[PWLocalpoint startWithZoneManagers:@[[LPCustomProximityZoneManager sharedManager]]];
````



Interact with iBeacon
--------------

 We created an [sample application](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon) help you integrate with iBeacon, you just need copy the following class to your project and replace the URL _**https://dl.dropboxusercontent.com/u/117922424/beacons-2x.json**_ with yours in `LPBeaconManager.m`. In the meanwhile, we strongly recommend you keep a copy to `beacons.json` in your application, which is used when it's failed to fetch beacon information from remote.
- [LPBeaconManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconManager.h)
- [LPBeaconManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconManager.m)
- [LPBeaconZone.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconZone.h)
- [LPBeaconZone.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconZone.m)



Interact with 3rd-party SDK
--------------

You just need to forward the proximity events when 3rd-party SDK fires:

````objective-c
// Entry event
[self.proximityZoneManager enteredZone:zone];

// Exit event
[self.proximityZoneManager exitedZone:zone];
````
