PIPSResourceUploadListener provides a callback to be invoked when
[[PIPSResourceManager|Class-PIPSResourceManager]] will load or fail loading of the user file to the server. The callback is
invoked in the UI thread.

Referenced from: [[PIPSResourceManager|Class-PIPSResourceManager]].

```Objective-C
@protocol PIPSResourceUploadListener

- (void)onUploaded;

- (void)onFailed:(nullable NSError *)error;

@end
```