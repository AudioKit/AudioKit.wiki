# Extensions on AVAudioPCMBuffer

## Initializers

### `init?(url:)`

Read the contents of the url into this buffer

``` swift
public convenience init?(url: URL) throws 
```

### `init?(file:)`

Read entire file and return a new AVAudioPCMBuffer with its contents

``` swift
public convenience init?(file: AVAudioFile) throws 
```

## Properties

### `md5`

Hash useful for testing

``` swift
public var md5: String 
```

### `isSilent`

``` swift
public var isSilent: Bool 
```

## Methods

### `audition()`

Audition the buffer. Especially useful in AudioKit testing

``` swift
public func audition() 
```

### `toFloatChannelData()`

Returns audio data as an `Array` of `Float` Arrays.

``` swift
public func toFloatChannelData() -> FloatChannelData? 
```

If stereo:

  - `floatChannelData?[0]` will contain an Array of left channel samples as `Float`

  - `floatChannelData?[1]` will contains an Array of right channel samples as `Float`

### `peak()`

Find peak in the buffer

``` swift
public func peak() -> Peak? 
```

#### Returns

A Peak struct containing the time, frame position and peak amplitude

### `normalize()`

``` swift
public func normalize() -> AVAudioPCMBuffer? 
```

  - Returns: A normalized buffer

### `reverse()`

``` swift
public func reverse() -> AVAudioPCMBuffer? 
```

  - Returns: A reversed buffer

### `fade(inTime:outTime:linearRamp:)`

``` swift
public func fade(inTime: Double,
                     outTime: Double,
                     linearRamp: Bool = false) -> AVAudioPCMBuffer? 
```

  - Returns: A new buffer from this one that has fades applied to it. Pass 0 for either parameter
    if you only want one of them. The ramp is exponential by default.

### `append(_:)`

Add to an existing buffer

``` swift
public func append(_ buffer: AVAudioPCMBuffer) 
```

#### Parameters

  - buffer: Buffer to append

### `append(_:startingFrame:frameCount:)`

Add to an existing buffer with specific starting frame and size

``` swift
public func append(_ buffer: AVAudioPCMBuffer,
                       startingFrame: AVAudioFramePosition,
                       frameCount: AVAudioFrameCount) 
```

#### Parameters

  - buffer: Buffer to append
  - startingFrame: Starting frame location
  - frameCount: Number of frames to append

### `copy(from:readOffset:frames:)`

Copies data from another PCM buffer.  Will copy to the end of the buffer (frameLength), and
increment frameLength. Will not exceed frameCapacity.

``` swift
@discardableResult public func copy(from buffer: AVAudioPCMBuffer,
                                        readOffset: AVAudioFrameCount = 0,
                                        frames: AVAudioFrameCount = 0) -> AVAudioFrameCount 
```

#### Parameters

  - buffer: The source buffer that data will be copied from.
  - readOffset: The offset into the source buffer to read from.
  - frames: The number of frames to copy from the source buffer.

#### Returns

The number of frames copied.

### `copyFrom(startSample:)`

Copy from a certain point tp the end of the buffer

``` swift
public func copyFrom(startSample: AVAudioFrameCount) -> AVAudioPCMBuffer? 
```

#### Parameters

  - startSample: Point to start copy from

#### Returns

an AVAudioPCMBuffer copied from a sample offset to the end of the buffer.

### `copyTo(count:)`

Copy from the beginner of a buffer to a certain number of frames

``` swift
public func copyTo(count: AVAudioFrameCount) -> AVAudioPCMBuffer? 
```

#### Parameters

  - count: Length of frames to copy

#### Returns

an AVAudioPCMBuffer copied from the start of the buffer to the specified endSample.

### `extract(from:to:)`

Extract a portion of the buffer

``` swift
public func extract(from startTime: TimeInterval,
                        to endTime: TimeInterval) -> AVAudioPCMBuffer? 
```

#### Parameters

  - startTime: The time of the in point of the extraction
  - endTime: The time of the out point

#### Returns

A new edited AVAudioPCMBuffer
