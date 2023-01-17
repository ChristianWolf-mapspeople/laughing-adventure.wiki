PIPSLocationInfo class is used for storing location parameters: identifier, version and name. PIPSLocationInfo instance can be obtained from [[PIPSLocationListListener|class-PIPSLocationListListener]] after the locations list will be downloaded from the server.

Referenced from: [[PIPSLocationListListener|Class-PIPSLocationListListener]].

```Objective-C
@interface PIPSLocationInfo : NSObject

@property (nonatomic, readonly) int32_t id;

@property (nonatomic, readonly) int32_t version;

@property (nonatomic, readonly, nonnull) NSString * name;

@end
```

## Public fields

* `id` - location's id in personal account
* `version` - location's version
* `name` - location's name in personal account
