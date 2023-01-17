PIPSZoneManager class is used for notifying about entering or leaving zones.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

## Public methods

### Function addZoneListener
```Objective-C
- (void)addZoneListener:(nullable id<PIPSZoneListener>)listener;
```

Function is used for adding [[PIPSZoneListener|Class-PIPSZoneListener]] class element which will notify about entering or leaving zones.

##### Parameters
 * `listener` — [[PIPSZoneListener|Class-PIPSZoneListener]] class element.

### Function removeZoneListener
```Objective-C
- (void)removeZoneListener:(nullable id<PIPSZoneListener>)listener;
```

Function is used for removing previously added [[PIPSZoneListener|Class-PIPSZoneListener]] class element.

##### Parameters
 * `listener` — [[PIPSZoneListener|Class-PIPSZoneListener]] class element.
