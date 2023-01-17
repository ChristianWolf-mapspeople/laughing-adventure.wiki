PIPSGestureRecognizerDelegate delegate is used for overriding response to the handled gestures.

```Objective-C
@protocol PIPSGestureRecognizerDelegate <NSObject>
@optional

- (BOOL)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizeSingleTapGesture:(CGPoint)location;

- (BOOL)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizeDoubleTapGesture:(CGPoint)location;

- (BOOL)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizeLongPressGesture:(CGPoint)location;

- (BOOL)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizePanGesture:(CGPoint)displacement;

- (BOOL)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizePinchGesture:(CGPoint)location;

- (void)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizeSingleTapGesture:(CGPoint)location;

- (void)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizeDoubleTapGesture:(CGPoint)location;

- (void)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizeLongPressGesture:(CGPoint)location;

- (void)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizePanGesture:(CGPoint)displacement;

- (void)locationView:(PIPSLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizePinchGesture:(CGPoint)location;

@end
```
