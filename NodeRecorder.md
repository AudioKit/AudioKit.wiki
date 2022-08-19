# NodeRecorder

Simple audio recorder class, requires a minimum buffer length of 128 samples (.short)

``` swift
open class NodeRecorder: NSObject 
```

## Inheritance

`NSObject`

## Nested Type Aliases

### `RawAudioDataHandler`

Callback type

``` swift
public typealias RawAudioDataHandler = ([Float]) -> Void
```

## Initializers

### `init(node:fileDirectoryURL:bus:shouldCleanupRecordings:rawDataTapHandler:)`

Initialize the node recorder

``` swift
public init(node: Node,
                fileDirectoryURL: URL? = nil,
                bus: Int = 0,
                shouldCleanupRecordings: Bool = true,
                rawDataTapHandler: RawAudioDataHandler? = nil) throws
```

Recording buffer size is Settings.recordingBufferLength

#### Parameters

  - node: Node to record from
  - fileDirectoryPath: Directory to write audio files to
  - bus: Integer index of the bus to use
  - shouldCleanupRecordings: Determines if recorded files are deleted upon deinit (default = true)
  - rawDataTapHandler: Raw audio data callback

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

### `isPaused`

True if we are paused

``` swift
public private(set) var isPaused = false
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

### `rawDataTapHandler`

Callback of incoming audio floating point values for monitoring purposes

``` swift
public var rawDataTapHandler: RawAudioDataHandler?
```

## Methods

### `openFile(file:)`

Open file a for recording

``` swift
public func openFile(file: inout AVAudioFile?) 
```

#### Parameters

  - file: Reference to the file you want to record to Has to be optional because the file will be set to `nil` after recording.

### `closeFile(file:)`

Close file after recording

``` swift
public func closeFile(file: inout AVAudioFile?) 
```

#### Parameters

  - file: Reference to the file you want to close

### `createAudioFile(fileDirectoryURL:)`

Returns a CAF file in specified directory suitable for writing to via Settings.audioFormat

``` swift
public static func createAudioFile(fileDirectoryURL: URL = URL(fileURLWithPath: NSTemporaryDirectory())) -> AVAudioFile? 
```

### `removeRecordedFiles()`

When done with this class, remove any audio files that were created with createAudioFile()

``` swift
public static func removeRecordedFiles() 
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

### `pause()`

Pause recording

``` swift
public func pause() 
```

### `resume()`

Resume recording

``` swift
public func resume() 
```

### `reset()`

Reset the AVAudioFile to clear previous recordings

``` swift
public func reset() throws 
```

### `createNewFile()`

Creates a new audio file for recording

``` swift
public func createNewFile() 
```
