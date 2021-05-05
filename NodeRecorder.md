# NodeRecorder

Simple audio recorder class, requires a minimum buffer length of 128 samples (.short)

``` swift
open class NodeRecorder: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init(node:file:bus:)`

Initialize the node recorder

``` swift
public init(node: Node,
                file: AVAudioFile? = NodeRecorder.createTempFile(),
                bus: Int = 0) throws 
```

Recording buffer size is Settings.recordingBufferLength

#### Parameters

  - node: Node to record from
  - file: Audio file to record to
  - bus: Integer index of the bus to use

## Properties

### `node`

The node we record from

``` swift
public private(set) var node: Node
```

### `isRecording`

True if we are recording.

``` swift
public private(set) var isRecording = false
```

### `durationToRecord`

An optional duration for the recording to auto-stop when reached

``` swift
open var durationToRecord: Double = 0
```

### `recordedDuration`

Duration of recording

``` swift
open var recordedDuration: Double 
```

### `recordFormat`

If non-nil, attempts to apply this as the format of the specified output bus. This should
only be done when attaching to an output bus which is not connected to another node; an
error will result otherwise.
The tap and connection formats (if non-nil) on the specified bus should be identical.
Otherwise, the latter operation will override any previously set format.

``` swift
open var recordFormat: AVAudioFormat?
```

Default is nil.

### `audioFile`

return the AVAudioFile for reading

``` swift
open var audioFile: AVAudioFile? 
```

## Methods

### `createTempFile()`

Returns a CAF file in the NSTemporaryDirectory suitable for writing to via Settings.audioFormat

``` swift
public static func createTempFile() -> AVAudioFile? 
```

### `removeTempFiles()`

When done with this class, remove any temp files that were created with createTempFile()

``` swift
public static func removeTempFiles() 
```

### `record()`

Start recording

``` swift
public func record() throws 
```

### `stop()`

Stop recording

``` swift
public func stop() 
```

### `reset()`

Reset the AVAudioFile to clear previous recordings

``` swift
public func reset() throws 
```
