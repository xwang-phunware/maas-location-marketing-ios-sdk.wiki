Create BLE Management Files
--------------

 We created an [sample application](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon) help you integrate with iBeacon, you just need copy the following class to your project and replace the URL _**https://dl.dropboxusercontent.com/u/117922424/beacons.json**_ with yours in `LPBeaconManager.m`. In the meanwhile, we strongly recommend you keep a copy to `beacons.json` in your application, which is used when it's failed to fetch beacon information from remote.
- [LPBeaconManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconManager.h)
- [LPBeaconManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconManager.m)
- [LPBeaconZone.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconZone.h)
- [LPBeaconZone.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon/PWLMSample/BLE/LPBeaconZone.m)



Interact with Localpoint SDK
--------------

Start monitoring inside beacons when entering a geofence, and stop monitoring them after exiting the geofence in your location listener.

Here is the code what you need to do in your location listener

````objective-c
- (void)onEntry:(id<ILPLocation>)location {
    // Start monitoring beacons in the geofence
    [[PWBeaconManager sharedManager] startMonitorBeaconsInGeofence:[[location getID] getValue]];
}

- (void)onExit:(id<ILPLocation>)location {
    // Stop monitoring the bacons in the geofence
    [[PWBeaconManager sharedManager] stopMonitorBeaconsInGeofence:[[location getID] getValue]];
}
````
