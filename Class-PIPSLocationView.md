PIPSLocationView class is used for showing the map and its elements on the device screen.

```Objective-C
@interface PIPSLocationView : UIView

- (instancetype)initWithFrame:(CGRect)frame;

- (void) setSublocationId: (int) sublocationId;

- (PIPSCircleMapObject *) addCircleMapObject;

- (bool) removeCircleMapObject: (PIPSCircleMapObject *) circleMapObject;

- (PIPSIconMapObject *) addIconMapObject;

- (bool) removeIconMapObject: (PIPSIconMapObject *) iconMapObject;

- (PIPSPolylineMapObject *) addPolylineMapObject;

- (bool) removePolylineMapObject: (PIPSPolylineMapObject *) polylineMapObject;

- (void) requestRender;

@property (assign, nonatomic) CGFloat minZoomFactor;

@property (assign, nonatomic) CGFloat maxZoomFactor;

@property (assign, nonatomic) CGFloat zoomFactor;

@property (weak, nonatomic, nullable) id<PIPSPickListener> pickListener;

@end
```

## Public fields

* `gestureDelegate` - gesture delegate is used for realising [[PIPSGestureRecognizerDelegate delegate|Delegate-PIPSGestureRecognizerDelegate]] which will be used for working with handled gestures.

* `pickListener` - gesture delegate is used for [[PIPSPickListener delegate|Delegate-PIPSPickListener]] which will be used for delivering picking results.

## Public methods

### Function setSublocation
```Objective-C
- (void) setSublocationId: (int) sublocationId;
```

Function sets the sublocation for current downloaded and set location.

##### Parameters
 * `sublocationId` — id of the sublocation.


### Functions addCircleMapObject / removeCircleMapObject
```Objective-C
- (PIPSCircleMapObject *) addCircleMapObject;
```

Function is used for creating circle map object on location view and getting it.

##### Return value
[[PIPSCircleMapObject class|class-PIPSCircleMapObject]] element.


```Objective-C
- (bool) removeCircleMapObject: (PIPSCircleMapObject *) circleMapObject;
```

Function is used for removing circle map object from location view

##### Parameters
 * `circleMapObject` — [[PIPSCircleMapObject class|class-PIPSCircleMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong

### Functions addIconMapObject / removeIconMapObject
```Objective-C
- (PIPSIconMapObject *) addIconMapObject;
```

Function is used for creating icon map object on location view and getting it.

##### Return value
[[PIPSIconMapObject class|class-PIPSIconMapObject]] element.


```Objective-C
- (bool) removeIconMapObject: (PIPSIconMapObject *) iconMapObject;
```

Function is used for removing icon map object from location view

##### Parameters
 * `iconMapObject` — [[PIPSIconMapObject class|class-PIPSIconMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong

### Functions addPolylineMapObject / removePolylineMapObject
```Objective-C
- (PIPSPolylineMapObject *) addPolylineMapObject;
```

Function is used for creating polyline map object on location view and getting it.

##### Return value
[[PIPSPolylineMapObject class|class-PIPSPolylineMapObject]] element.


```Objective-C
- (bool) removePolylineMapObject: (PIPSPolylineMapObject *) polylineMapObject;
```

Function is used for removing polyline map object from location view

##### Parameters
 * `polylineMapObject` — [[PIPSPolylineMapObject class|class-PIPSPolylineMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong


### Function getZoomFactor / setZoomFactor
ZoomFactor — pixels per meter parameter how to scale location view

```Objective-C
- (float) getZoomFactor;
```

Function is used for getting current zoom factor of location view

##### Return value
`float` - current zoom factor

```Objective-C
- (void) setZoomFactor: (float) zoomFactor;
```

Set zoom factor of the location view

##### Parameters
 * `zoomFactor` — pixels per meter value


### Functions pickMapObjectAt
```Objective-C
- (void)pickMapObjectAt:(CGPoint)viewPosition;
```

Function is used for picking map object on location view.
Results will be returned in a callback to the object set by [[pickListener|Class-PIPSLocationView]]

##### Parameters
 * `viewPosition` — position in the view to pick from, in logical pixels.
