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