PIPSBitmapRegionDecoder class is used for getting UIImage from byte array.

Referenced from: [[PIPSResourceManager|Class-PIPSResourceManager]].

## Public methods

### Function newInstance
```Objective-C
+ (nullable PIPSBitmapRegionDecoder *)newInstance:(nonnull NSData *)data
                                         length:(int32_t)length;
```

Function returns the instance of PIPSBitmapRegionDecoder, which could be used for decoding byte array to UIImage.

##### Parameters
 * `data` — byte array of compressed image data.
 * `length` — length of `data` byte array.

##### Return value
PIPSBitmapRegionDecoder class instance.

### Function decodeRegion
```Objective-C
- (nullable UIImage *)decodeRegion:(nonnull PIPSRectangle *)rect
                        sampleSize:(int32_t)sampleSize;
```

Function decodes a rectangle region in the image specified by rect.

##### Parameters
 * `rect` — byte array of image data.
 * `sampleSize` — if set to a value > 1, requests the decoder to subsample the original image, returning a smaller image to save memory.


##### Return value
UIImage class instance.
