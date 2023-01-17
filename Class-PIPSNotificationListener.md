PIPSNotificationListener provides a callback to be invoked when [[PIPSNotificationManager|Class-PIPSNotificationManager]] detects beacon with notification. The callback is invoked in the UI thread.

Referenced from: [[PIPSNotificationManager|Class-PIPSNotificationManager]].

```Objective-C
@protocol PIPSNotificationListener

- (void)onNotificationLoaded:(nullable PIPSNotification *)notification;

- (void)onNotificationFailed:(nullable NSError *)error;

@end

```
