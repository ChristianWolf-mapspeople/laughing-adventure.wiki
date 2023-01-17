PIPSNavigationManager class is used for evaluating navigation and calculating users' position.

Referenced from: [[PIPSSdk|Class-PIPSSdk]].

## Public methods

### Function addPositionListener
```Objective-C
- (void)addPositionListener:(nullable id<PIPSPositionListener>)listener;
```

Function is used for adding [[PIPSPositionListener|Class-PIPSPositionListener]] class element which will notify about new user position.

##### Parameters
 * `listener` — [[PIPSPositionListener|Class-PIPSPositionListener]] class element.

### Function startLogRecording
```Objective-C
- (void)startLogRecording;
```

Function is used for starting log recording.

### Function stopLogRecording
```Objective-C
- (void)stopLogRecording;
```

Function is used for stopping log recording, which will be saved as `.log` file.
