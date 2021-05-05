# PeakLimiter

AudioKit version of Apple's PeakLimiter Audio Unit

``` swift
open class PeakLimiter: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:attackTime:decayTime:preGain:)`

Initialize the peak limiter node

``` swift
public init(
        _ input: Node,
        attackTime: AUValue = 0.012,
        decayTime: AUValue = 0.024,
        preGain: AUValue = 0) 
```

#### Parameters

  - input: Input node to process
  - attackTime: Attack Time (Secs) ranges from 0.001 to 0.03 (Default: 0.012)
  - decayTime: Decay Time (Secs) ranges from 0.001 to 0.06 (Default: 0.024)
  - preGain: Pre Gain (dB) ranges from -40 to 40 (Default: 0)

## Properties

### `attackTime`

Attack Time (Secs) ranges from 0.001 to 0.03 (Default:​ 0.012)

``` swift
@Parameter public var attackTime: AUValue
```

### `decayTime`

Decay Time (Secs) ranges from 0.001 to 0.06 (Default:​ 0.024)

``` swift
@Parameter public var decayTime: AUValue
```

### `preGain`

Pre Gain (dB) ranges from -40 to 40 (Default:​ 0)

``` swift
@Parameter public var preGain: AUValue
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted = true
```

## Methods

### `start()`

Function to start, play, or activate the node, all do the same thing

``` swift
public func start() 
```

### `stop()`

Function to stop or bypass the node, both are equivalent

``` swift
public func stop() 
```
