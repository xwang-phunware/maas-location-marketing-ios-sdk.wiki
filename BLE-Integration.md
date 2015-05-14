Interact with iBeacon
--------------

 We created an [sample application](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon) help you integrate with iBeacon, you just need copy the following class to your project and replace the URL _**https://dl.dropboxusercontent.com/u/117922424/beacons.json**_ with yours in `LPBeaconManager.m`. In the meanwhile, we strongly recommend you keep a copy to `beacons.json` in your application, which is used when it's failed to fetch beacon information from remote.
- [LPBeaconManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconManager.h)
- [LPBeaconManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconManager.m)
- [LPBeaconZone.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconZone.h)
- [LPBeaconZone.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconZone.m)



Interact with 3rd-party SDK
--------------

Start PWLocalpoint service with `PWLPGeoZoneManager` and `PWLPProximityZoneManager`:

````objective-c
[PWLocalpoint startWithZoneManagers:@[[LPCustomGeoZoneManager sharedManager],
                                          [LPCustomProximityZoneManager sharedManager]]];
````

Forward the proximity events when 3rd-party SDK fires proximity events:

````objective-c
// Entry event
[self.proximityZoneManager enteredZone:zone];

// Exit event
[self.proximityZoneManager exitedZone:zone];
````
