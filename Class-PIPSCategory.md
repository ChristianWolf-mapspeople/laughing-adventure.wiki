PIPSCategory class is used for storing venue categories.

Referenced from: [[PIPSLocation|Class-PIPSLocation]], [[PIPSVenue|Class-PIPSVenue]].

```Objective-C
@interface PIPSCategory : NSObject

@property (nonatomic, readonly) int32_t id;

@property (nonatomic, readonly, nonnull) NSString * name;

@property (nonatomic, readonly, nullable) NSString * imageId;

@end
```

## Public fields

* `id` - category identifier
* `name` - location's name in personal account
* `imageId` - image id, which could be used for getting [[PIPSImage|Class-PIPSImage]] using [[PIPSResourceManager|Class-PIPSResourceManager]]