PIPSLocationListListener provides a callback to be invoked when the list of locations will be downloaded from the server. The callback is invoked in the UI thread.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

```Objective-C
@protocol PIPSLocationListListener

- (void)onLocationListLoaded:(nonnull NSDictionary<NSNumber *, PIPSLocationInfo *> *)locationInfos;

- (void)onLocationListFailed:(nullable NSError *)error;

@end
```