PIPSLocationEditListener provides a callback to be invoked when the location will be changed or uploaded using [[PIPSLocationEditManager class|Class-PIPSLocationEditManager]]. The callback is invoked in the UI thread.

Referenced from: [[PIPSLocationEditManager|Class-PIPSLocationEditManager]].

```Objective-C
@protocol PIPSLocationEditListener

- (void)onLocationUploaded;

- (void)onUploadProgress:(int32_t)received
                   total:(int32_t)total;

- (void)onLocationEditError:(nullable NSError *)error;

@end
```