PIPSSensorMeasurement class is used for notifying users about new scanned sensors through [[PIPSMeasurementListener|Class-PIPSMeasurementListener].

Referenced from: [[PIPSMeasurementManager|Class-PIPSMeasurementManager]], [[PIPSMeasurementListener|Class-PIPSMeasurementListener]].

```Objective-C
@interface PIPSSensorMeasurement : NSObject

@property (nonatomic, readonly) PIPSSensorType type;

@property (nonatomic, readonly, nonnull) PIPSVector3d * values;

@end
```

## Public fields

* `type` - Type of the sensor, which equals to one of the next enum elements:
  - **ACCELEROMETER**
  - **MAGNETOMETER**
  - **GYROSCOPE**
  - **BAROMETER**
  - **LOCATION**
  - **ORIENTATION**
* `values` - values of sensor as vector with 3 params.
