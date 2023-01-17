PIPSLocationListener provides a callback to be invoked when [[PIPSLocationManager class|Class-PIPSLocationManager]] downloads the location from server or load it from the storage. The callback is invoked in the UI thread.

Referenced from: [[PIPSLocationManager|Class-PIPSLocationManager]].

```Objective-C
@protocol PIPSLocationListener

- (void)onLocationLoaded:(nullable PIPSLocation *)location;

- (void)onDownloadProgress:(int32_t)received
                     total:(int32_t)total;

- (void)onLocationFailed:(nullable NSError *)error;

@end
```