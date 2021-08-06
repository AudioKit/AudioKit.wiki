# HighShelfFilter

AudioKit version of Apple's HighShelfFilter Audio Unit

``` swift
public class HighShelfFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutOffFrequency:gain:)`

Initialize the high shelf filter node

``` swift
public init(
        _ input: Node,
        cutOffFrequency: AUValue = cutOffFrequencyDef.defaultValue,
        gain: AUValue = gainDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - cutOffFrequency: Cut Off Frequency (Hertz) ranges from 10000 to 22050 (Default: 10000)
  - gain: Gain (decibels) ranges from -40 to 40 (Default: 0)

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

### `cutOffFrequencyDef`

Specification details for cutOffFrequency

``` swift
public static let cutOffFrequencyDef 
```

### `cutOffFrequency`

Cut Off Frequency (Hertz) ranges from 10000 to 22050 (Default:​ 10000)

``` swift
@Parameter(cutOffFrequencyDef) public var cutOffFrequency: AUValue
```

### `gainDef`

Specification details for gain

``` swift
public static let gainDef 
```

### `gain`

Gain (decibels) ranges from -40 to 40 (Default:​ 0)

``` swift
@Parameter(gainDef) public var gain: AUValue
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
