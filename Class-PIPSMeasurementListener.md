PIPSMeasurementListener provides a callback to be invoked when
[[PIPSMeasurementManager|Class-PIPSMeasurementManager]] updates the sensors and signals data. The callback is
invoked in the UI thread.

Referenced from: [[PIPSMeasurementManager|Class-PIPSMeasurementManager]], [[PIPSSensorMeasurement|Class-PIPSSensorMeasurement]], [[PIPSSignalMeasurement|Class-PIPSSignalMeasurement]].

```Objective-C
@protocol PIPSMeasurementListener

- (void)onSensorMeasurementDetected:(nonnull NSDictionary<NSNumber *, PIPSSensorMeasurement *> *)sensors;

- (void)onSignalMeasurementDetected:(nonnull NSDictionary<NSString *, PIPSSignalMeasurement *> *)signals;

@end
```