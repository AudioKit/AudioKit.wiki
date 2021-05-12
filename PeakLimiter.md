# PeakLimiter

AudioKit version of Apple's PeakLimiter Audio Unit

``` swift
public class PeakLimiter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:attackTime:decayTime:preGain:)`

Initialize the peak limiter node

``` swift
public init(
        _ input: Node,
        attackTime: AUValue = attackTimeDef.defaultValue,
        decayTime: AUValue = decayTimeDef.defaultValue,
        preGain: AUValue = preGainDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - attackTime: Attack Time (seconds) ranges from 0.001 to 0.03 (Default: 0.012)
  - decayTime: Decay Time (seconds) ranges from 0.001 to 0.06 (Default: 0.024)
  - preGain: Pre Gain (decibels) ranges from -40 to 40 (Default: 0)

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

### `attackTimeDef`

Specification details for attackTime

``` swift
public static let attackTimeDef 
```

### `attackTime`

Attack Time (seconds) ranges from 0.001 to 0.03 (Default:​ 0.012)

``` swift
@Parameter(attackTimeDef) public var attackTime: AUValue
```

### `decayTimeDef`

Specification details for decayTime

``` swift
public static let decayTimeDef 
```

### `decayTime`

Decay Time (seconds) ranges from 0.001 to 0.06 (Default:​ 0.024)

``` swift
@Parameter(decayTimeDef) public var decayTime: AUValue
```

### `preGainDef`

Specification details for preGain

``` swift
public static let preGainDef 
```

### `preGain`

Pre Gain (decibels) ranges from -40 to 40 (Default:​ 0)

``` swift
@Parameter(preGainDef) public var preGain: AUValue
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
