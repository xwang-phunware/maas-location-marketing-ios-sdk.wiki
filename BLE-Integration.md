# Introduction

The location marketing SDK has support for triggering geofence entry and exit events explicitly at the application level. Using this functionality you can re-purpose specific geofences as beacons and then trigger events based on beacons instead of geofences. To accomplish this:

1. Create a geofence for each beacon, save the geofence identifier.
2. Create a JSON file that lists all your beacon-geofence identifier mappings.
3. Integrate `LPBeaconManager` and `LPBeaconZone` classes into your application.
4. Subscribe to a location listener and insert callbacks to start/stop monitoring beacons.

See below for detailed information for each step.

## 1. Create A Geofence For Each Beacon

Every beacon must have a corresponding geofence identifier in order to trigger the appropriate campaigns. We recommend creating a geofence in an inaccessible area such as Antarctica. If you have 100 beacons you should have 100 geofences.

## 2. Create a JSON file for your beacons.

You will need to create a JSON file that contains a list of all your beacons. Every beacon must have a a geofence identifier prefixed with `LP_BLE_` and an outreach geofence identifier, proximity value which maps to a valid `CLProximity` and beacon information. 

**NOTE**: The outreach geofence identifier is what will be use to start monitoring/ranging for beacons on entry and stop monitoring/ranging for beacons on exit. 

### JSON Example

```json
[
    {
        "name": "Beacon name, this field is optional",
        "geofenceId": "LP_BLE_52422",
        "outreachGeofenceId": "6311",
        "proximity": 2,
        "beacon": {
            "uuid": "36518401-C4CD-49EF-202A-35E5B135901C",
            "major": 100,
            "minor": 5423
        }
    },
    ...
]
```


## 3. Start with *LPProximityZoneManager*
--------------

You need to start PWLocalpoint service with your specified `LPProximityZoneManager` and keep a reference for interacting with it. Here is example for creating a singleton PWLPCustomProximityZoneManager ([PWLPCustomProximityZoneManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Listeners/LPCustomProximityZoneManager.h) / [PWLPCustomProximityZoneManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/All%20Features/PWLMSample/Listeners/LPCustomProximityZoneManager.m)).

Then you can start with it in the `application: didFinishLaunchingWithOptions:` of application delegate (.m) file.
````objective-c
[PWLocalpoint startWithZoneManagers:@[[GPS Zone Manager],[LPCustomProximityZoneManager sharedManager]]];
````



## 4. Interact with iBeacon
--------------

 We created an [sample application](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/iBeacon) help you integrate with iBeacon, you just need copy the following class to your project and replace the URL _**https://dl.dropboxusercontent.com/u/117922424/beacons.json**_ with yours in `LPBeaconManager.m`. In the meanwhile, we strongly recommend you keep a copy to `beacons.json` in your application, which is used when it's failed to fetch beacon information from remote.
- [LPBeaconManager.h](https://github.com/phunware/maas-localpoint-ios-sdk/blob/master/Sample/LocalpointTester_iOS/Localpoint/BLE/PWBeaconManager.h)
- [LPBeaconManager.m](https://github.com/phunware/maas-localpoint-ios-sdk/blob/master/Sample/LocalpointTester_iOS/Localpoint/BLE/PWBeaconManager.m)
- [LPBeaconZone.h](https://github.com/phunware/maas-localpoint-ios-sdk/blob/master/Sample/LocalpointTester_iOS/Localpoint/BLE/PWBeacon.h)
- [LPBeaconZone.m](https://github.com/phunware/maas-localpoint-ios-sdk/blob/master/Sample/LocalpointTester_iOS/Localpoint/BLE/PWBeacon.h)



## 5. Interact with 3rd-party SDK
--------------

You just need to forward the proximity events when 3rd-party SDK fires:

````objective-c
// Entry event
[self.proximityZoneManager enteredZone:zone];

// Exit event
[self.proximityZoneManager exitedZone:zone];
````
