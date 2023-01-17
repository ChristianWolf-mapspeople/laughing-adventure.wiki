PIPSLocationManager class is used for downloading and working with location.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

## Public methods

### Function addLocationListener
```Objective-C
- (void)addLocationListener:(nullable id<PIPSLocationListener>)listener;
```

Function is used for adding [[PIPSLocationListener|Class-PIPSLocationListener]] class element which will notify about newly downloaded and set location.

##### Parameters
 * `listener` — [[PIPSLocationListener|Class-PIPSLocationListener]] class element.

### Function removeLocationListener
```Objective-C
- (void)removeLocationListener:(nullable id<PIPSLocationListener>)listener;
```

Function is used for removing previously added [[PIPSLocationListener|Class-PIPSLocationListener]] class element.

##### Parameters
 * `listener` — [[PIPSLocationListener|Class-PIPSLocationListener]] class element.

### Function setLocationId
```Objective-C
- (void)setLocationId:(int32_t)locationId;
```

Function is used for setting current location, which will be downloaded from server or from storage, if it was downloaded before.

##### Parameters
 * `locationId ` — id of [[PIPSLocation|Class-PIPSLocation]] class element, which could be took from [[PIPSLocationInfo|Class-PIPSLocationInfo]].

### Function getLocationId
```Objective-C
- (int32_t)getLocationId;
```

Function is used for getting current location id.

##### Return value
Id of current set location.
