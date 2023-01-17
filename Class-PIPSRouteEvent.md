PIPSRouteEvent class is used for storing the route path events.

Referenced from: [[PIPSRoutePath|Class-PIPSRoutePath]].

```Objective-C
@interface PIPSRouteEvent : NSObject

@property (nonatomic, readonly) PIPSRouteEventType type;

@property (nonatomic, readonly) int32_t value;

@property (nonatomic, readonly) float distance;

@end
```

## Public fields

* `type` - element of NS_ENUM RouteEventType (one on `TURN_LEFT`, `TURN_RIGHT` or `TRANSITION`)
* `value` - event value, which's meaning depends on the event type:
  * for events of the type `TURN_LEFT` it means turning angle in degrees in counter-clockwise direction;
  * for events of the type `TURN_RIGHT` it means turning angle in degrees in clockwise direction;
  * for events of the type `TRANSITION` it means the sublocation identifier to which the transition should be done.
* `distance` - distance from the beginning of the path to the current route event (in meters)
