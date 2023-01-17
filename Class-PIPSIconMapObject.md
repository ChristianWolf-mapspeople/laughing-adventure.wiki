PIPSIconMapObject class is used for showing icon objects on the map.

Referenced from: [[PIPSLocationView|Class-PIPSLocationView]].

## Public methods

### Functions setPosition / setPositionAnimated
```Objective-C
- (BOOL)setPosition:(nonnull PIPSLocationPoint *)point;
```

Function sets the position of icon object on the map.

##### Parameters
 * `point` — location point in metric coordinates.

##### Return value
* `true` if success `false` if smth was wrong

```Objective-C
- (BOOL)setPositionAnimated:(nonnull PIPSLocationPoint *)point
                   duration:(float)duration
                       type:(PIPSAnimationType)type;
```

Function sets the position of icon object on the map with animation

##### Parameters
 * `point` — location point in metric coordinates.
 * `duration` — animation duration in sec
 * `type` — [[PIPSAnimationType|Class-PIPSAnimationType]] type of animation

##### Return value
* `true` if success `false` if smth was wrong


### Function setSize
```Objective-C
- (BOOL)setSize:(float)width
         height:(float)height;
```

Function sets the size of icon object in pixels.

##### Parameters
 * `width` — width of the icon object in pixels
 * `height` — height of the icon object in pixels

### Function setVisible
```Objective-C
- (BOOL)setVisible:(BOOL)visible;
```
Function is used for setting the visibility of circle object on the map.

### Function setBitmap
```java
- (BOOL)setBitmap:(nullable UIImage *)bitmap;
```

Function is used for setting bitmap of map object.

##### Parameters
 * `bitmap` — UIImage raster object
