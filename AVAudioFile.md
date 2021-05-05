# Extensions on AVAudioFile

## Initializers

### `init(url:fromBuffer:)`

Convenience init to instantiate a file from an AVAudioPCMBuffer.

``` swift
public convenience init(url: URL, fromBuffer buffer: AVAudioPCMBuffer) throws 
```

## Properties

### `duration`

Duration in seconds

``` swift
public var duration: TimeInterval 
```

### `peak`

returns the max level in the file as a Peak struct

``` swift
public var peak: AVAudioPCMBuffer.Peak? 
```

## Methods

### `toAVAudioPCMBuffer()`

converts to a 32 bit PCM buffer

``` swift
public func toAVAudioPCMBuffer() -> AVAudioPCMBuffer? 
```

### `toFloatChannelData()`

converts to Swift friendly Float array

``` swift
public func toFloatChannelData() -> FloatChannelData? 
```

### `extract(to:from:to:fadeInTime:fadeOutTime:)`

Will return a 32bit CAF file with the format of this buffer

``` swift
@discardableResult public func extract(to outputURL: URL,
                                           from startTime: TimeInterval,
                                           to endTime: TimeInterval,
                                           fadeInTime: TimeInterval = 0,
                                           fadeOutTime: TimeInterval = 0) -> AVAudioFile? 
```

### `extract(to:from:to:fadeInTime:fadeOutTime:options:completionHandler:)`

``` swift
public func extract(to url: URL,
                        from startTime: TimeInterval,
                        to endTime: TimeInterval,
                        fadeInTime: TimeInterval = 0,
                        fadeOutTime: TimeInterval = 0,
                        options: FormatConverter.Options? = nil,
                        completionHandler: FormatConverter.FormatConverterCallback? = nil) 
```

  - Returns: An extracted section of this file of the passed in conversion options
