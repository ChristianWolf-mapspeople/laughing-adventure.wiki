PIPSRoutePath class is used for storing the route path between the two points on the location.

Referenced from: [[PIPSPosition|Class-PIPSPosition]], [[PIPSRouteListener|Class-PIPSRouteListener]].

```Objective-C
@interface PIPSRoutePath : NSObject

@property (nonatomic, readonly) float length;

@property (nonatomic, nonnull, readonly) NSArray<PIPSRouteEvent *> * events;

@property (nonatomic, nonnull, readonly) NSArray<PIPSLocationPoint *> * points;

@end
```

## Public fields

* `length` - route length (in meters)
* `events` - sequence of route events on the route path (see class [[PIPSRouteEvent|class-PIPSRouteEvent]])
* `points` - sequence of points composing the path (see class [[PIPSLocationPoint|class-PIPSLocationPoint]])
