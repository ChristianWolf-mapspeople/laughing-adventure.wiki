PIPSZoneListener provides a callback to be invoked when [[PIPSZoneManager|Class-PIPSZoneManager]] detects entering/leaving zone events. The callback is invoked in the UI thread.

Referenced from: [[PIPSZoneManager|Class-PIPSZoneManager]], [[PIPSZone|Class-PIPSZone]].

```Objective-C
@protocol PIPSZoneListener

- (void)onEnterZone:(nullable PIPSZone *)zone;

- (void)onLeaveZone:(nullable PIPSZone *)zone;

@end

```
