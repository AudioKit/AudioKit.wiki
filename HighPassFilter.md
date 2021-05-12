# HighPassFilter

AudioKit version of Apple's HighPassFilter Audio Unit

``` swift
public class HighPassFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutoffFrequency:resonance:)`

Initialize the high pass filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = cutoffFrequencyDef.defaultValue,
        resonance: AUValue = resonanceDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff Frequency (Hertz) ranges from 10 to 22050 (Default: 6900)
  - resonance: Resonance (decibels) ranges from -20 to 40 (Default: 0)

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

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Cutoff Frequency (Hertz) ranges from 10 to 22050 (Default:​ 6900)

``` swift
@Parameter(cutoffFrequencyDef) public var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
public static let resonanceDef 
```

### `resonance`

Resonance (decibels) ranges from -20 to 40 (Default:​ 0)

``` swift
@Parameter(resonanceDef) public var resonance: AUValue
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
