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
public func reset() 
```

### `scheduleMIDIEvent(event:offset:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Schedule an event with an offset

``` swift
public func scheduleMIDIEvent(event: MIDIEvent, offset: UInt64 = 0) 
```

#### Parameters

  - event: MIDI Event to schedule
  - offset: Time in samples

</dd>
</dl>

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted: Bool 
```

### `start()`

Start the node

``` swift
public func start() 
```

### `stop()`

Stop the node

``` swift
public func stop() 
```

### `play()`

Play the node

``` swift
public func play() 
```

### `bypass()`

Bypass the node

``` swift
public func bypass() 
```

### `parameters`

All parameters on the Node

``` swift
public var parameters: [NodeParameter] 
```

### `setupParameters()`

Set up node parameters using reflection

``` swift
public func setupParameters() 
```

### `au`

Audio Unit for AudioKit

``` swift
public var au: AudioKitAU 
```

### `trigger()`

Trigger the sound with current parameters

``` swift
public func trigger() 
```

### `openGate()`

Start the gate

``` swift
public func openGate() 
```

### `closeGate()`

Stop the gate

``` swift
public func closeGate() 
```

### `trigger(note:velocity:)`

Trigger the sound with a set of parameters

``` swift
public func trigger(note: MIDINoteNumber, velocity: MIDIVelocity = 127) 
```

#### Parameters

  - note: MIDI note number
  - velocity: Amplitude or volume expressed as a MIDI Velocity 0-127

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
