# AudioPlayer

Wrapper for AVAudioPlayerNode.

``` swift
public class AudioPlayer: Node, Toggleable
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init()`

Initialize audio player

``` swift
public init()
```

## Properties

### `isStarted`

Is player playing?

``` swift
var isStarted: Bool
```

### `playerNode`

The underlying player node

``` swift
var playerNode
```

### `mixerNode`

If sample rate conversion is needed

``` swift
var mixerNode
```

## Methods

### `scheduleFile(_:at:completionHandler:)`

Schedule a file

``` swift
public func scheduleFile(_ file: AVAudioFile, at when: AVAudioTime?, completionHandler: AVAudioNodeCompletionHandler? = nil)
```

#### Parameters

  - file: AVAudioFile to schedule
  - when: What time to schedule for
  - completionHandler: Callback on completion

### `scheduleBuffer(_:at:options:completionHandler:)`

Schedule a buffer

``` swift
public func scheduleBuffer(_ buffer: AVAudioPCMBuffer, at when: AVAudioTime?, options: AVAudioPlayerNodeBufferOptions = [], completionHandler: AVAudioNodeCompletionHandler? = nil)
```

#### Parameters

  - buffer: PCM Buffer
  - when: What time to schedule for
  - options: Options for looping
  - completionHandler: Callbackk on completion

### `play()`

Play audio player

``` swift
public func play()
```

### `start()`

Start audio player

``` swift
public func start()
```

### `stop()`

Stop audio player

``` swift
public func stop()
```

### `pause()`

Pause audio player

``` swift
public func pause()
```
