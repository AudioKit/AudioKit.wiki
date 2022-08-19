# Node

Node in an audio graph.

``` swift
public protocol Node: AnyObject 
```

## Inheritance

`AnyObject`

## Default Implementations

### `connectionTreeDescription`

Nice printout of all the node connections

``` swift
public var connectionTreeDescription: String 
```

### `reset()`

Reset the internal state of the unit
Fixes issues such as https:​//github.com/AudioKit/AudioKit/issues/2046

``` swift
func reset() 
```

### `scheduleMIDIEvent(event:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Schedule an event with an offset

``` swift
func scheduleMIDIEvent(event: MIDIEvent, offset: UInt64 = 0) 
```

#### Parameters

  - event: MIDI Event to schedule
  - offset: Time in samples

</dd>
</dl>

### `isStarted`

``` swift
var isStarted: Bool 
```

### `start()`

``` swift
func start() 
```

### `stop()`

``` swift
func stop() 
```

### `play()`

``` swift
func play() 
```

### `bypass()`

``` swift
func bypass() 
```

### `outputFormat`

``` swift
var outputFormat: AVAudioFormat 
```

### `parameters`

All parameters on the Node

``` swift
var parameters: [NodeParameter] 
```

### `setupParameters()`

Set up node parameters using reflection

``` swift
func setupParameters() 
```

### `install(tap:bufferSize:)`

``` swift
public func install(tap: Tap, bufferSize: UInt32) 
```

## Requirements

### connections

Nodes providing audio input to this node.

``` swift
var connections: [Node] 
```

### avAudioNode

Internal AVAudioEngine node.

``` swift
var avAudioNode: AVAudioNode 
```

### start()

Start the node

``` swift
func start()
```

### stop()

Stop the node

``` swift
func stop()
```

### bypass()

Bypass the node

``` swift
func bypass()
```

### isStarted

Tells whether the node is processing (ie. started, playing, or active)

``` swift
var isStarted: Bool 
```

### outputFormat

Audio format to use when connecting this node.
Defaults to `Settings.audioFormat`.

``` swift
var outputFormat: AVAudioFormat 
```
