PIPSPickListener delegate is used for delivering picked map objects

```Objective-C
@protocol PIPSPickListener <NSObject>

- (void)onMapObjectPickComplete:(nullable PIPSMapObjectPickResult *)mapObjectPickResult
                 screenPosition:(nonnull PIPSPoint *)screenPosition;

@end
```
