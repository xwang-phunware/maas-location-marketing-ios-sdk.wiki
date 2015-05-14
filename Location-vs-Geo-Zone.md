Geofence vs Geo Zone
--------------

Geofence location has been renamed as Geo Zone since v3.x



LPLocationManager vs PWLPGeoZoneManager
--------------

You can directly get the singleton instance of `LPLocationManager` to interact with messages in v2.x.

In v3.x, you have to manually instantiate `PWLPGeoZoneManager` and keep a reference for you cross-project use, and `PWLPGeoZoneManager` only returns available zones and monitoring zones.

````objective-c
// Get available geozones
[LPCustomGeoZoneManager sharedManager].availableZones;

// Get zones currently being monitored
[LPCustomGeoZoneManager sharedManager].monitoredZones;
````


LPLocationListener vs PWLPZoneManagerDelegate / Notification
--------------

The delegate example: [LPCustomGeoZoneManager](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPCustomGeoZoneManager.m)

The notification example: [LPZoneEventListener](https://github.com/xwang-phunware/maas-location-marketing-ios-sdk/blob/master/Samples/Custom%20Listeners/PWLMSample/Listeners/LPZoneEventListener.m)

