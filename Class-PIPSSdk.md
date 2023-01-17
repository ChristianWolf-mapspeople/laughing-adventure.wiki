Class PIPSSdk contains a list of static functions for initializing library, and list of functions for getting access to the managers, each of which will provide different opportunities for working with SDK.

## Public Methods

### Function setUserHash
```Objective-C
+ (void)setUserHash:(nonnull NSString *)userHash;
```

This function initialises the user hash value of PIPSSdk.

##### Parameters
 * `userHash` — user security key.

### Function setServer
```Objective-C
+ (void)setServer:(nonnull NSString *)server;
```

This function initialises the server value of PIPSSdk.

##### Parameters
 * `server` — server URL (in the format `http[s]://host[:port]`, e.g. `"https://ips.navigine.test.kontakt.io"`).

### Function getInstance
```Objective-C
+ (nullable PIPSSdk *)getInstance;
```

This function initializes Navigation library and returns PIPSSdk instance.

##### Return value
PIPSSdk instance, which could be used for getting managers.

### Function getLocationListManager
```Objective-C
- (nullable PIPSLocationListManager *)getLocationListManager;
```

This function returns the [[PIPSLocationListManager|Class-PIPSLocationListManager]] class instance.

##### Return value
PIPSLocationListManager instance, which could be used for working with the list of [[PIPSLocationInfos|Class-PIPSLocationInfo]].

### Function getLocationManager
```Objective-C
- (nullable PIPSLocationManager *)getLocationManager;
```

This function returns the [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.

##### Return value
PIPSLocationManager instance, which could be used for working with the [[PIPSLocation|Class-PIPSLocation]].

### Function getNavigationManager
```Objective-C
- (nullable PIPSNavigationManager *)getNavigationManager:(nullable PIPSLocationManager *)locationManager;
```

This function returns the [[PIPSNavigationManager|Class-PIPSNavigationManager]] class instance.

##### Parameters
 * `locationManager ` — [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.


##### Return value
PIPSNavigationManager instance, which could be used for working with the [[PIPSPosition|Class-PIPSPosition]].

### Function getRouteManager
```Objective-C
- (nullable PIPSRouteManager *)getRouteManager:(nullable PIPSLocationManager *)locationManager
                           navigationManager:(nullable PIPSNavigationManager *)navigationManager;
```

This function returns the [[PIPSRouteManager|Class-PIPSRouteManager]] class instance.

##### Parameters
 * `locationManager ` — [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.
 * `navigationManager ` — [[PIPSNavigationManager|Class-PIPSNavigationManager]] class instance.

##### Return value
PIPSRouteManager instance, which could be used for working making routes, setting target points. (See [[PIPSRoutePath class|Class-PIPSRoutePath]]).

### Function getZoneManager
```Objective-C
- (nullable PIPSZoneManager *)getZoneManager:(nullable PIPSLocationManager *)locationManager
                         navigationManager:(nullable PIPSNavigationManager *)navigationManager;
```

This function returns the [[PIPSZoneManager|Class-PIPSZoneManager]] class instance.

##### Parameters
 * `locationManager ` — [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.
 * `navigationManager ` — [[PIPSNavigationManager|Class-PIPSNavigationManager]] class instance.

##### Return value
PIPSZoneManager instance, which could be used for working with zones and detecting enter and leave events. (See [[PIPSZone class|Class-PIPSZone]]).

### Function getNotificationManager
```Objective-C
- (nullable PIPSNotificationManager *)getNotificationManager:(nullable PIPSLocationManager *)locationManager;
```

This function returns the [[PIPSNotificationManager|Class-PIPSNotificationManager]] class instance.

##### Parameters
 * `locationManager ` — [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.

##### Return value
PIPSNotificationManager instance, which could be used for working with notifications when detecting beacons. (See [[PIPSNotification class|Class-PIPSNotification]]).

### Function getMeasurementManager
```Objective-C
- (nullable PIPSMeasurementManager *)getMeasurementManager;
```

This function returns the [[PIPSMeasurementManager|Class-PIPSMeasurementManager]] class instance.

##### Return value
PIPSMeasurementManager instance, which could be used for working with signals and sensors. (See [[PIPSSignalMeasurement|Class-PIPSSignalMeasurement]] and [[PIPSSensorMeasurement|Class-PIPSSensorMeasurement]] classes).

### Function getLocationEditManager
```Objective-C
- (nullable PIPSLocationEditManager *)getLocationEditManager:(nullable PIPSLocationManager *)locationManager;
```

This function returns the [[PIPSLocationEditManager|Class-PIPSLocationEditManager]] class instance.

##### Parameters
 * `locationManager ` — [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.

##### Return value
PIPSLocationEditManager instance, which could be used for modifying location and uploading changes to the server. (See [[PIPSLocation class|Class-PIPSLocation]]).

### Function getResourceManager
```Objective-C
- (nullable PIPSResourceManager *)getResourceManager:(nullable PIPSLocationManager *)locationManager;
```

This function returns the [[PIPSResourceManager|Class-PIPSResourceManager]] class instance.

##### Parameters
 * `locationManager ` — [[PIPSLocationManager|Class-PIPSLocationManager]] class instance.

##### Return value
PIPSResourceManager instance, which could be used for working with images, uploading user files and events, working with log files.

## Usage example

Do not forget to set your User Hash and server before getting the instance of PIPSSdk, so it would be correctly initialised!

```Objective-C
...

  PIPSSdk.setUserHash( /* Your User Hash*/ );
  PIPSSdk.setServer( /* Server Url */ );
  var mPIPSSdk = PIPSSdk.getInstance();

  var mLocationListManager = mPIPSSdk.getLocationListManager();
  var mLocationManager     = mPIPSSdk.getLocationManager();
  var mNavigationManager   = mPIPSSdk.getNavigationManager(mLocationManager);
  var mRouteManager        = mPIPSSdk.getRouteManager(mLocationManager, navigationManager: mNavigationManager);
  var mMeasurementManager  = mPIPSSdk.getMeasurementManager();
  var mResourceManager     = mPIPSSdk.getResourceManager(mLocationManager);

...
```