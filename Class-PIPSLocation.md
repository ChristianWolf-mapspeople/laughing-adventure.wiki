PIPSLocation class is used for storing location parameters: identifier, version,
name, a list of sublocations, etc. PIPSLocation instance can be obtained from [[PIPSLocationManager|class-PIPSLocationManager]]
using [[PIPSLocationListeners'|class-PIPSLocationListener]] callback, when the location is loaded.

Referenced from: [[PIPSLocationManager|Class-PIPSLocationManager]].

```Objective-C
@interface PIPSLocation : NSObject

- (nullable PIPSElevationGraph *)getElevationGraph:(nonnull NSString *)tag;

- (nonnull NSArray<NSString *> *)getGraphTags;

- (nullable PIPSSublocation *)getSublocationById:(int32_t)id;

- (nullable PIPSCategory *)getCategoryById:(int32_t)id;

@property (nonatomic, readonly) int32_t id;

@property (nonatomic, readonly) int32_t version;

@property (nonatomic, nonnull, readonly) NSString * name;

@property (nonatomic, nonnull, readonly) NSString * descript;

@property (nonatomic, nonnull, readonly) NSArray<PIPSCategory *> * categories;

@property (nonatomic, nonnull, readonly) NSArray<PIPSSublocation *> * sublocations;

@end
```

## Public fields

* `id` - location's id in personal account
* `version` - location's version
* `name` - location's name in personal account
* `descript` - location's description in personal account
* `sublocations` - array with sublocations of your location
* `categories` - array with categories of your location

## Public methods

### Function getElevationGraph
```Objective-C
- (nullable PIPSElevationGraph *)getElevationGraph:(nonnull NSString *)tag;
```
Function is used for getting elevation graph by tag.

##### Parameters
 * `tag` — the elevation graph tag.

##### Return value
The [[PIPSElevationGraph|Class-PIPSElevationGraph]] of the current location.

### Function getGraphTags
```Objective-C
- (nonnull NSArray<NSString *> *)getGraphTags;
```
Function is used for getting graph tags, like default, alternative, etc.

##### Return value
Array of names of graph tags.

### Function getSublocationById
```Objective-C
- (nullable PIPSSublocation *)getSublocationById:(int32_t)id;
```
Function is used for obtaining a sublocation with the specified identifier from the current location.

##### Parameters
 * `id` — the sublocation identifier.

##### Return value
The [[PIPSSublocation|Class-PIPSSublocation]] of the current location with the specified
identifier, if it exists. If sublocation with the specified identifier doesn't
exist, function returns `null`.

### Function getCategoryById
```Objective-C
- (nullable PIPSCategory *)getCategoryById:(int32_t)id;
```
Function is used for obtaining a category with the specified identifier from the current location.

##### Parameters
 * `id` — the category identifier.

##### Return value
The [[PIPSCategory |Class-PIPSCategory]] of the current location with the specified
identifier, if it exists. If category with the specified identifier doesn't
exist, function returns `null`.
