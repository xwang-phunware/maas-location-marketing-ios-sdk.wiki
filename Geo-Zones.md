Start with Custom *PWLPGeoZoneManager*
--------------

Create your own custom geo zone manager ([LPCustomGeoZoneManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPCustomGeoZoneManager.h) / [LPCustomGeoZoneManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPCustomGeoZoneManager.m)).

Then start PWLocalpoint with your custom geo zone manager instead of the standard in the `application: didFinishLaunchingWithOptions:` of application delegate (.m) file.
````objective-c
[PWLocalpoint startWithZoneManagers:@[[LPCustomGeoZoneManager sharedManager]]];
````




Get Geo Zones via Custom Geo Zone Manager
--------------

````objective-c
// Get available geozones
[LPCustomGeoZoneManager sharedManager].availableZones;

// Get zones currently being monitored
[LPCustomGeoZoneManager sharedManager].monitoredZones;
````



Subscribe to Geo Zone Events via Custom Geo Zone Manager
--------------

````objective-c
// Get available geozones
[LPCustomGeoZoneManager sharedManager].availableZones;

// Get zones currently being monitored
[LPCustomGeoZoneManager sharedManager].monitoredZones;
````