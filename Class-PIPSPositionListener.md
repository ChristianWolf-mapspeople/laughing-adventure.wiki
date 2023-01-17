PIPSPositionListener provides a callback to be invoked when
[[PIPSNavigationManager|Class-PIPSNavigationManager]] updates the position of the Android device. The callback is
invoked in the UI thread.

Referenced from: [[PIPSNavigationManager|Class-PIPSNavigationManager]], [[PIPSRouteManager|Class-PIPSRouteManager]].

```Objective-C
@protocol PIPSPositionListener

- (void)onPositionUpdated:(nonnull PIPSPosition *)position;

- (void)onPositionError:(nullable NSError *)error;

@end
```