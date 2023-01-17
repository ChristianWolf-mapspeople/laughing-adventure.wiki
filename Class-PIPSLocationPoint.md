Class PIPSLocationPoint is used for representing certain positions (points) within the
location.

Referenced from: [[PIPSRoutePath|Class-PIPSRoutePath]], [[PIPSZone|Class-PIPSZone]].

```Objective-C
@interface PIPSLocationPoint : NSObject

@property (nonatomic, readonly, nonnull) PIPSPoint * point;

@property (nonatomic, readonly) int32_t locationId;

@property (nonatomic, readonly) int32_t sublocationId;

@end
```

## Public fields

* `locationId` - location id where point placed
* `sublocationId` - sublocation id where point placed
* `point` - X and Y coordinates in meters as Point (within the sublocation)