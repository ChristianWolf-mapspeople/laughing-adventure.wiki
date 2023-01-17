PIPSSublocation class is used for storing sublocation parameters: identifier, name,
width, heigth, etc. The list of sublocations for the current location
can be obtained from PIPSLocation class using public method [[PIPSLocation.getSublocations|Class-PIPSLocation#function-getsublocations]].

Referenced from: [[PIPSLocation|Class-PIPSLocation]].

```Objective-C
@interface PIPSSublocation : NSObject

- (nonnull PIPSLocationPoint *)globalToLocal:(nonnull PIPSGlobalPoint *)globalPoint;

- (nonnull PIPSGlobalPoint *)localToGlobal:(nonnull PIPSLocationPoint *)localPoint;

- (nullable PIPSGraph *)getGraph:(nonnull NSString *)tag;

- (nullable PIPSVenue *)getVenueById:(int32_t)id;

- (nullable PIPSZone *)getZoneById:(int32_t)id;

@property (nonatomic, readonly) int32_t id;

@property (nonatomic, readonly) int32_t location;

@property (nonatomic, nonnull, readonly) NSString * name;

@property (nonatomic, nonnull, readonly) NSString * imageId;

@property (nonatomic, readonly) float width;

@property (nonatomic, readonly) float height;

@property (nonatomic, readonly) float azimuth;

@property (nonatomic, nonnull, readonly) NSArray<PIPSBeacon *> * beacons;

@property (nonatomic, nonnull, readonly) NSArray<PIPSEddystone *> * eddystones;

@property (nonatomic, nonnull, readonly) NSArray<PIPSWifi *> * wifis;

@property (nonatomic, nonnull, readonly) NSArray<PIPSVenue *> * venues;

@property (nonatomic, nonnull, readonly) NSArray<PIPSZone *> * zones;

@end
```

## Public fields

* `id` - sublocation's id in personal account
* `location` - location's id
* `name` - sublocation's name in personal account
* `imageId` - image id, which could be used for getting [[PIPSImage|Class-PIPSImage]] using [[PIPSResourceManager|Class-PIPSResourceManager]]
* `width` - sublocation's width (in meters)
* `height` - sublocation's height (in meters)
* `azimuth` - sublocation's azimuth angle (in degrees, clockwise)
* `beacons` - list of beacons, attached to this sublocation (see [[PIPSBeacon|Class-PIPSBeacon]] class)
* `eddystones` - list of eddystones, attached to this sublocation (see [[PIPSEddystone|Class-PIPSEddystone]] class)
* `wifis` - list of wifis, attached to this sublocation (see [[PIPSWifi|Class-PIPSWifi]] class)
* `venues` - list of venues, attached to this sublocation (see [[PIPSVenue|Class-PIPSVenue]] class)
* `zones` - list of zones from this sublocation (see [[PIPSZone|Class-PIPSZone]] class)

## Public methods

### Function localToGlobal
```Objective-C
- (nonnull PIPSGlobalPoint *)localToGlobal:(nonnull PIPSLocationPoint *)localPoint;
```

Function is used for converting the local sublocation coordinates to the global
geographic coordinates (latitude and longitude) using the geographic binding of
the sublocation.

##### Parameters
 * `localPoint` — the sublocation's local point.

##### Return value

Global point — the geographical latitude and longitude, corresponding to the specified position within the sublocation.

### Function globalToLocal
```Objective-C
- (nonnull PIPSLocationPoint *)globalToLocal:(nonnull PIPSGlobalPoint *)globalPoint;
```

Function is used for converting the global geographic coordinates (latitude and longitude)
to the local sublocation coordinates (x and y) using the geographic binding of the sublocation.

##### Parameters
 * `globalPoint` — the sublocation's global point.

##### Return value

The location point within the sublocation corresponding to the specified global point.

### Function getGraph
```Objective-C
- (nullable PIPSGraph *)getGraph:(nonnull NSString *)tag;
```

Function is used for getting graph of the sublimation by tag.

##### Parameters
 * `tag ` — the graph's tag.

##### Return value

The `PIPSGraph` element of the sublocation.

### Function getVenueById
```Objective-C
- (nullable PIPSVenue *)getVenueById:(int32_t)id;
```

##### Parameters
 * `id ` — the identifier of the venue.

##### Return value

Function returns the venue (within the current sublocation) with the specified identifier or `nil` if no such venue exists.

### Function getZoneById
```Objective-C
- (nullable PIPSZone *)getZoneById:(int32_t)id;
```

##### Parameters
 * `id ` — the identifier of the zone.

##### Return value

Function returns the zone (within the current sublocation) with the specified identifier or `nil` if no such zone exists.