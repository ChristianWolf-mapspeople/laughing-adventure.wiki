PIPSNotificationManager class is used for notifying when you meet the beacon with some actions.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

## Public methods

### Function addNotificationListener
```Objective-C
- (void)addNotificationListener:(nullable id<PIPSNotificationListener>)listener;
```

Function is used for adding [[PIPSNotificationListener|Class-PIPSNotificationListener]] class element which will notify about meeting the beacons with some attached action.

##### Parameters
 * `listener` — [[PIPSNotificationListener|Class-PIPSNotificationListener]] class element.

### Function removeNotificationListener
```Objective-C
- (void)removeNotificationListener:(nullable id<PIPSNotificationListener>)listener;
```

Function is used for removing previously added [[PIPSNotificationListener|Class-PIPSNotificationListener]] class element.

##### Parameters
 * `listener` — [[PIPSNotificationListener|Class-PIPSNotificationListener]] class element.
