# AudioPlayer

Wrapper for AVAudioPlayerNode with a simplified API. The player exists in two interchangeable modes
either playing from memory (isBuffered) or streamed from disk. Longer files are recommended to be
played from disk. If you want seamless looping then buffer it. You can still loop from disk, but the
loop will not be totally seamless.

``` swift
public class AudioPlayer: Node 
```

## Inheritance

[`Node`](./Node), [`HasInternalConnections`](./HasInternalConnections)

## Initializers

### `init()`

Create an AudioPlayer with default properties and nothing pre-loaded

``` swift
public init() 
```

### `init?(file:buffered:)`

Create an AudioPlayer from file, optionally choosing to buffer it

``` swift
public init?(file: AVAudioFile, buffered: Bool? = nil) 
```

### `init?(url:buffered:)`

Create an AudioPlayer from URL, optionally choosing to buffer it

``` swift
public convenience init?(url: URL, buffered: Bool? = nil) 
```

### `init?(buffer:)`

Create an AudioPlayer from an existing buffer

``` swift
public convenience init?(buffer: AVAudioPCMBuffer) 
```

## Properties

### `isStarted`

Synonym for isPlaying

``` swift
public var isStarted: Bool 
```

### `connections`

Nodes providing input to this node.

``` swift
public var connections: [Node] 
```

### `playerNode`

The underlying player node

``` swift
public private(set) var playerNode 
```

### `mixerNode`

The output of the AudioPlayer and provides sample rate conversion if needed

``` swift
public private(set) var mixerNode 
```

### `avAudioNode`

The internal AVAudioEngine AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

### `volume`

Just the playerNode's property, values above 1 will have gain applied

``` swift
public var volume: AUValue 
```

### `isPlaying`

Whether or not the playing is playing

``` swift
public internal(set) var isPlaying: Bool = false
```

### `isPaused`

Whether or not the playing is paused

``` swift
public internal(set) var isPaused: Bool = false
```

### `isScheduled`

Will be true if there is an existing schedule event

``` swift
public var isScheduled: Bool 
```

### `isBuffered`

If the player is currently using a buffer as an audio source

``` swift
public var isBuffered: Bool 
```

### `isReversed`

Will reverse the file and convert to a buffered format if it's not already

``` swift
public var isReversed: Bool 
```

### `isLooping`

When buffered this should be called before scheduling events. For disk streaming
this could be called at any time before a file is done playing

``` swift
public var isLooping: Bool = false 
```

### `isSeeking`

Indicates the player is in the midst of a seek operation

``` swift
public internal(set) var isSeeking: Bool = false
```

### `duration`

Length of the audio file in seconds

``` swift
public var duration: TimeInterval 
```

### `completionHandler`

Completion handler to be called when file or buffer is done playing.
This also will be called when looping from disk,
but no completion is called when looping seamlessly when buffered

``` swift
public var completionHandler: AVAudioNodeCompletionHandler?
```

### `file`

The file to use with the player. This can be set while the player is playing.

``` swift
public var file: AVAudioFile? 
```

### `buffer`

The buffer to use with the player. This can be set while the player is playing

``` swift
public var buffer: AVAudioPCMBuffer? 
```

### `isEditTimeEnabled`

Boolean that determines whether the edit time is enabled (default:​ true)

``` swift
public var isEditTimeEnabled: Bool 
```

### `editStartTime`

Get or set the edit start time of the player.

``` swift
public var editStartTime: TimeInterval 
```

### `editEndTime`

Get or set the edit end time of the player. Setting to 0 will effectively remove
the edit and set to the duration of the player

``` swift
public var editEndTime: TimeInterval 
```

## Methods

### `scheduleBuffer(_:at:options:)`

Schedule a buffer to play at a a specific time, with options

``` swift
@available(*, deprecated, renamed: "schedule(at:)")
    public func scheduleBuffer(_ buffer: AVAudioPCMBuffer,
                               at when: AVAudioTime?,
                               options: AVAudioPlayerNodeBufferOptions = []) 
```

#### Parameters

  - buffer: Buffer to play
  - when: Time to pay
  - options: Buffer options

### `scheduleBuffer(url:at:options:)`

Schedule a buffer to play from a URL, at a a specific time, with options

``` swift
@available(*, deprecated, renamed: "schedule(at:)")
    public func scheduleBuffer(url: URL,
                               at when: AVAudioTime?,
                               options: AVAudioPlayerNodeBufferOptions = []) 
```

#### Parameters

  - url: URL Location of buffer
  - when: Time to pay
  - options: Buffer options

### `scheduleFile(_:at:)`

Schedule a file to play at a a specific time

``` swift
@available(*, deprecated, renamed: "schedule(at:)")
    public func scheduleFile(_ file: AVAudioFile,
                             at when: AVAudioTime?) 
```

#### Parameters

  - file: File to play
  - when: Time to play
  - options: Buffer options

### `play(from:to:at:completionCallbackType:)`

Play now or at a future time

``` swift
public func play(from startTime: TimeInterval? = nil,
                     to endTime: TimeInterval? = nil,
                     at when: AVAudioTime? = nil,
                     completionCallbackType: AVAudioPlayerNodeCompletionCallbackType = .dataPlayedBack) 
```

#### Parameters

  - when: What time to schedule for. A value of nil means now or will use a pre-existing scheduled time.
  - completionCallbackType: Constants that specify when the completion handler must be invoked.

### `pause()`

Pauses audio player. Calling play() will resume from the paused time.

``` swift
public func pause() 
```

### `resume()`

Resumes audio player from paused time

``` swift
public func resume() 
```

### `getCurrentTime()`

Gets the accurate playhead time regardless of seeking and pausing
Can't be relied on if playerNode has its playstate modified directly

``` swift
public func getCurrentTime() -> TimeInterval 
```

### `seek(time:)`

Sets the player's audio file to a certain time in the track (in seconds)
and respects the players current play state

``` swift
public func seek(time: TimeInterval) 
```

  - time seconds into the audio file to set playhead

### `start()`

Synonym for play()

``` swift
public func start() 
```

### `stop()`

Stop audio player. This won't generate a callback event

``` swift
public func stop() 
```

### `schedule(at:completionCallbackType:)`

Schedule a file or buffer. You can call this to schedule playback in the future
or the player will call it when play() is called to load the audio data

``` swift
public func schedule(at when: AVAudioTime? = nil,
                         completionCallbackType: AVAudioPlayerNodeCompletionCallbackType = .dataPlayedBack) 
```

#### Parameters

  - when: What time to schedule for
  - completionCallbackType: Constants that specify when the completion handler must be invoked.

### `load(url:buffered:)`

Load file at a URL, optionally buffered

``` swift
public func load(url: URL, buffered: Bool? = nil) throws 
```

#### Parameters

  - url: URL of the audio file
  - buffered: Boolean of whether you want the audio buffered

### `load(file:buffered:preserveEditTime:)`

Load an AVAudioFIle, optionally buffered

``` swift
public func load(file: AVAudioFile,
                     buffered: Bool? = nil,
                     preserveEditTime: Bool = false) throws 
```

#### Parameters

  - file: File to play
  - buffered: Boolean of whether you want the audio buffered
  - preserveEditTime: Boolean - keep the previous edit time region? (default: false)

### `load(buffer:)`

Load a buffer for playing directly

``` swift
public func load(buffer: AVAudioPCMBuffer) 
```

#### Parameters

  - buffer: Buffer to play

### `makeInternalConnections()`

called in the connection chain to attach the playerNode

``` swift
public func makeInternalConnections() 
```
