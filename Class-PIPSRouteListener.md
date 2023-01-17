PIPSRouteListener provides a callback to be invoked when [[PIPSRouteManager |Class-PIPSRouteManager]] updates the routes to the target point or from point to point. The callback is invoked in the UI thread.

Referenced from: [[PIPSRouteManager|Class-PIPSRouteManager]].

```Objective-C
@protocol PIPSRouteListener

- (void)onPathsUpdated:(nonnull NSArray<PIPSRoutePath *> *)paths;

@end
```