# MultiChannelInputNodeTap.WriteableFile

An inner class to represent one channel of data to record to file

``` swift
public class WriteableFile: CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(url:fileFormat:channel:ioLatency:)`

Create the file, passing in an optional hardware latency

``` swift
public init(url: URL,
                    fileFormat: AVAudioFormat,
                    channel: Int32,
                    ioLatency: AVAudioFrameCount = 0) 
```

## Properties

### `description`

Simple description of the file

``` swift
public var description: String 
```

### `url`

The url being written to, persists after close

``` swift
public private(set) var url: URL
```

### `fileFormat`

The file format being written

``` swift
public private(set) var fileFormat: AVAudioFormat
```

### `channel`

The channel of the audio device this is reading from

``` swift
public private(set) var channel: Int32
```

### `file`

This is the internal file which is only valid when open for writing, then nil'd
out to allow its release

``` swift
public private(set) var file: AVAudioFile?
```

### `amplitude`

Current amplitude being written represented as RMS. Suitable for use with a VU meter

``` swift
public private(set) var amplitude: Float = 0
```

### `duration`

Total current duration of the file, will increment while writing

``` swift
public private(set) var duration: TimeInterval = 0
```

### `amplitudeArray`

An array of amplitude values used to create a temporary waveform for display
while recording is progressing

``` swift
public private(set) var amplitudeArray 
```

### `timestamp`

Timestamp when the first samples appear in the process block during writing

``` swift
public private(set) var timestamp: AVAudioTime?
```

### `ioLatency`

Should be set the amount of latency samples in the input device

``` swift
public private(set) var ioLatency: AVAudioFrameCount = 0
```

### `totalFramesRead`

The total samples read from the input stream

``` swift
public private(set) var totalFramesRead: AVAudioFrameCount = 0
```

### `totalFramesWritten`

The actual amount of samples written to file. In the case of using
calculated hardware latency, this would be less than the samples read
from the tap

``` swift
public private(set) var totalFramesWritten: AVAudioFramePosition = 0 
```

## Methods

### `process(buffer:time:write:)`

Handle incoming data from the tap

``` swift
public func process(buffer: AVAudioPCMBuffer, time: AVAudioTime, write: Bool) throws 
```

### `close()`

Release the file

``` swift
public func close() 
```
