# FlatFrequencyResponseReverb

This filter reiterates the input with an echo density determined by loop time. The attenuation rate is
independent and is determined by the reverberation time (defined as the time in seconds for a signal to
decay to 1/1000, or 60dB down from its original amplitude).  Output will begin to appear immediately.

``` swift
public class FlatFrequencyResponseReverb: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:reverbDuration:loopDuration:)`

Initialize this reverb node

``` swift
public init(
        _ input: Node,
        reverbDuration: AUValue = reverbDurationDef.defaultValue,
        loopDuration: AUValue = 0.1
        ) 
```

#### Parameters

  - input: Input node to process
  - reverbDuration: Seconds for a signal to decay to 1/1000, or 60dB down from its original amplitude.
  - loopDuration: The loop duration of the filter, in seconds. This can also be thought of as the delay time or “echo density” of the reverberation.

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```

### `reverbDurationDef`

Specification details for reverbDuration

``` swift
public static let reverbDurationDef 
```

### `reverbDuration`

Seconds for a signal to decay to 1/1000, or 60dB down from its original amplitude.

``` swift
@Parameter(reverbDurationDef) public var reverbDuration: AUValue
```
