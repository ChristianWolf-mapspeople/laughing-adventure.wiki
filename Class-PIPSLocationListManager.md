PIPSLocationListManager class is used for downloading locations list from the server and providing it to the user.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

## Public methods

### Function addLocationListListener
```Objective-C
- (void)addLocationListListener:(nullable id<PIPSLocationListListener>)listener;
```

Function is used for adding [[PIPSLocationListListener|Class-PIPSLocationListListener]] class element which will notify about newly downloaded location info list.

##### Parameters
 * `listener` — [[PIPSLocationListListener|Class-PIPSLocationListListener]] class element.


### Function removeLocationListListener
```Objective-C
- (void)removeLocationListListener:(nullable id<PIPSLocationListListener>)listener;
```

Function is used for removing previously added [[PIPSLocationListListener|Class-PIPSLocationListListener]] class element.

##### Parameters
 * `listener` — [[PIPSLocationListListener|Class-PIPSLocationListListener]] class element.
