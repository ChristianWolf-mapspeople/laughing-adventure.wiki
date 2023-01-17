PIPSResourceListener provides a callback to be invoked when
[[PIPSResourceManager|Class-PIPSResourceManager]] will load or fail loading of the image. The callback is
invoked in the UI thread.

Referenced from: [[PIPSResourceManager|Class-PIPSResourceManager]].

```Objective-C
@protocol PIPSResourceListener

- (void)onLoaded:(nonnull NSString *)imageId
           image:(nullable PIPSImage *)image;

- (void)onFailed:(nonnull NSString *)imageId
           error:(nullable NSError *)error;

@end
```