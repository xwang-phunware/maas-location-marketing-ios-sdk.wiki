Geofence vs Geo Zone
--------------

Geofence goes away since v3.x, we use Geo Zone instead.



LPLocationManager vs PWLPGeoZoneManager
--------------

Before v3.0, the instance reference of `LPLocationManager` is always keeping inside `[LPLocalpointService instance]` after service is stared, which provides a couple of methods for you query/fetch locations.

In v3.x, it's required to pass a instance of `PWLPGeoZoneManager` to start location marketing service, the passed instance should be kept for getting available zones and monitored zones whenever possible. 

````objective-c
// Get available geozones
NSArray *availableZones = geoZoneManager.availableZones;

// Get zones currently being monitored
NSArray *monitoredZones = geoZoneManager.monitoredZones;
````


LPLocationListener vs Delegate / Notification
--------------

Before v3.0, you need to set location listener for `[LPLocalpointService instance]` to get notified when location event occurs.

In v3.x, it's required to pass a instance of `PWLPGeoZoneManager` to start location marketing service, then any of location events will notify its delegation methods. 

Your `PWLPGeoZoneManager` example: [LPCustomGeoZoneManager](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPCustomGeoZoneManager.m)

The delegation of `PWLPGeoZoneManager` example: [LPZoneEventListener](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPZoneEventListener.m)

