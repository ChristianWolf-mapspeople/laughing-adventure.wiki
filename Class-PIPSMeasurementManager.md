PIPSMeasurementManager class is used for notifying about scanned signals and sensors.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

## Public methods

### Function addMeasurementListener
```Objective-C
- (void)addMeasurementListener:(nullable id<PIPSMeasurementListener>)listener;
```

Function is used for adding [[PIPSMeasurementListener|Class-PIPSMeasurementListener]] class element which will notify about scanned signals and sensors.

##### Parameters
 * `listener` — [[PIPSMeasurementListener|Class-PIPSMeasurementListener]] class element.

### Function removeMeasurementListener
```Objective-C
- (void)removeMeasurementListener:(nullable id<PIPSMeasurementListener>)listener;
```

Function is used for removing previously added [[PIPSMeasurementListener|Class-PIPSMeasurementListener]] class element.

##### Parameters
 * `listener` — [[PIPSMeasurementListener|Class-PIPSMeasurementListener]] class element.
