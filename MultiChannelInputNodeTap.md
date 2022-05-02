# MultiChannelInputNodeTap

MultiChannelInputNodeTap is a tap intended to process multiple channels of audio
from AVAudioInputNode, or the AVAudioEngine's inputNode. In the case of the engine
the input node will have a set of channels that correspond to the hardware being
used. This class will read from those channels and write discrete mono files for
each similar to how common DAWs record multiple channels from multiple inputs.

``` swift
public final class MultiChannelInputNodeTap 
```

## Initializers

### `init(inputNode:)`

Currently assuming to write mono files based on the channelMap

``` swift
public init(inputNode: AVAudioInputNode) 
```

## Properties

### `delegate`

Receive update events during the lifecycle of this class

``` swift
public weak var delegate: MultiChannelInputNodeTapDelegate?
```

### `fileChannels`

A simple name and channel pair for each channel being recorded

``` swift
public private(set) var fileChannels: [FileChannel]? 
```

### `files`

Collection of the files being recorded to

``` swift
@ThreadLockedAccessor public var files 
```

### `inputNode`

This node has one element. The format of the input scope reflects the audio
hardware sample rate and channel count.

``` swift
public private(set) var inputNode: AVAudioInputNode?
```

### `isRecording`

Is this class currently recording?

``` swift
public private(set) var isRecording = false 
```

### `recordFileType`

Records wave files, could be expanded in the future

``` swift
public private(set) var recordFileType = "wav"
```

### `recordFormat`

the incoming format from the audioUnit after the channel mapping.
Any number of channels of audio data

``` swift
public private(set) var recordFormat: AVAudioFormat?
```

### `bufferFormat`

the temp format of the buffer during processing, generally mono

``` swift
public private(set) var bufferFormat: AVAudioFormat?
```

### `fileFormat`

the ultimate file format to write to disk

``` swift
public private(set) var fileFormat: AVAudioFormat?
```

### `sampleRate`

sample rate for all formats and files, this will be pulled from the
format of the AVAudioInputNode

``` swift
public private(set) var sampleRate: Double = 48000
```

### `channels`

fileFormat and bufferFormat

``` swift
public private(set) var channels: UInt32 = 1
```

### `bitsPerChannel`

fileFormat only

``` swift
public private(set) var bitsPerChannel: UInt32 = 24
```

### `bufferSize`

The requested size of the incoming buffers. The implementation may choose another size.
I'm seeing it set to 4800 on macOS in general. Given that I'm unclear why they offer
us a choice

``` swift
public var bufferSize: AVAudioFrameCount 
```

### `recordEnabled`

Call to start watching the inputNode's incoming audio data.
Enables pre-recording monitoring, but must be enabled before recording as well.
If not enabled when record() is called, it will be enabled then. This is important
for showing audio input activity before actually printing to file.

``` swift
public var recordEnabled: Bool 
```

### `directory`

Base directory where to write files too such as an Audio Files directory.
You must set this prior to recording

``` swift
public var directory: URL?
```

### `recordCounter`

How many takes this class has done. Useful for naming output files by index

``` swift
public var recordCounter: Int 
```

### `startedAtTime`

Timestamp when recording is started

``` swift
public private(set) var startedAtTime: AVAudioTime?
```

### `stoppedAtTime`

Timestamp when recording is stopped

``` swift
public private(set) var stoppedAtTime: AVAudioTime?
```

### `durationRecorded`

How long the class was recording based on the startedAtTime and stoppedAtTime timestamps

``` swift
public var durationRecorded: TimeInterval? 
```

### `ioLatency`

Optional latency offset that you should set after determining the correct latency
for your hardware. This amount of samples will be skipped by the first write.
While AVAudioInputNode provides a `presentationLatency` value, I don't see the
value returned being accurate on macOS. For lack of the CoreAudio latency
calculations, you could use that value. Default value is zero.

``` swift
public var ioLatency: AVAudioFrameCount = 0
```

## Methods

### `prepare(channelMap:)`

Convenience function for testing

``` swift
public func prepare(channelMap: [Int32]) 
```

### `prepare(fileChannels:)`

Called with name and input channel pair. This allows you to associate
a filename with an incoming channel.

``` swift
public func prepare(fileChannels: [FileChannel]) 
```

#### Parameters

  - fileChannels: Name + Channel pairs to record to

### `record()`

The tap is running as long as recordEnable is true. This just sets a flag that says
write to file in the process block

``` swift
public func record() 
```

### `stop()`

Stops recording and closes files

``` swift
public func stop() 
```
