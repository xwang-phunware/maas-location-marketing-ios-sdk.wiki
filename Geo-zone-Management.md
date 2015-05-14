Start with Custom *PWLPGeoZoneManager*
--------------

Create your own custom geo zone manager ([LPCustomGeoZoneManager.h](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPCustomGeoZoneManager.h) / [LPCustomGeoZoneManager.m](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPCustomGeoZoneManager.m)).

Then start PWLocalpoint with your custom geo zone manager instead of the standard in the `application: didFinishLaunchingWithOptions:` of application delegate (.m) file.
````objective-c
[PWLocalpoint startWithZoneManagers:@[[LPCustomGeoZoneManager sharedManager]]];
````




Get Geo Zones
--------------

It's depending on the custom geo zone manager `LPCustomGeoZoneManager` and like the below:

````objective-c
// Get available geozones
[LPCustomGeoZoneManager sharedManager].availableZones;

// Get zones currently being monitored
[LPCustomGeoZoneManager sharedManager].monitoredZones;
````



Subscribe to Geo Zone Events
--------------

It's depending on the custom geo zone manager `LPCustomGeoZoneManager` and like the below:

````objective-c
@implementation LPZoneManagerDelegate

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager didEnterZone:(id<PWLPZone>)zone {
    // When entering a geo zone
}

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager didExitZone:(id<PWLPZone>)zone {
    // When exiting a geo zone
}

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager didAddZones:(NSArray *)zones {
    // When new geo zones are added
}

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager didModifyZones:(NSArray *)zones {
    // When geo zones are modified
}

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager didDeleteZones:(NSArray *)zoneIdentifiers {
    // When geo zones are deleted
}

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager didCheckInForZone:(id<PWLPZone>)zone {
    // When successfully checkin a geo zone
}

- (void)zoneManager:(id<PWLPZoneManager>)zoneManager failedCheckInForZone:(id<PWLPZone>)zone error:(NSError *)error {
    // When failed checkin a geo zone
}

@end
````