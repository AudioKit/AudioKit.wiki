# MultiSegmentAudioPlayer

audio player that can schedule many file segments

``` swift
public class MultiSegmentAudioPlayer: Node 
```

## Inheritance

[`Node`](./Node), [`HasInternalConnections`](./HasInternalConnections)

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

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

## Methods

### `play()`

starts the player

``` swift
public func play() 
```

### `stop()`

stops the player

``` swift
public func stop() 
```

### `playSegments(audioSegments:referenceTimeStamp:referenceNowTime:processingDelay:)`

schedules an array of segments of audio files and then starts the player

``` swift
public func playSegments(audioSegments: [StreamableAudioSegment],
                             referenceTimeStamp: TimeInterval = 0,
                             referenceNowTime: AVAudioTime? = nil,
                             processingDelay: TimeInterval = 0) 
```

#### Parameters

  - audioSegments: segments of audio files to be scheduled for playback
  - referenceTimeStamp: time to schedule against (think global time / timeline location / studio time)
  - referenceNowTime: used to share a single now time between many players
  - processingDelay: used to allow many players to process the scheduling of segments and then play in sync

### `scheduleSegments(audioSegments:referenceTimeStamp:referenceNowTime:processingDelay:)`

schedules an array of segments of audio files for playback

``` swift
public func scheduleSegments(audioSegments: [StreamableAudioSegment],
                                 referenceTimeStamp: TimeInterval = 0,
                                 referenceNowTime: AVAudioTime? = nil,
                                 processingDelay: TimeInterval = 0) 
```

  - Description:
    
      - the segments must be sorted by their playbackStartTime in chronological order
      - this has not been tested on overlapped segments (any most likely does not work for this use case)

#### Parameters

  - audioSegments: segments of audio files to be scheduled for playback
  - referenceTimeStamp: time to schedule against (think global time / timeline location / studio time)
  - referenceNowTime: used to share a single now time between many players
  - processingDelay: used to allow many players to process the scheduling of segments and then play in sync

### `makeInternalConnections()`

called in the connection chain to attach the playerNode

``` swift
public func makeInternalConnections() 
```
