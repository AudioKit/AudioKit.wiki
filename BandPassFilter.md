# BandPassFilter

AudioKit version of Apple's BandPassFilter Audio Unit

``` swift
public class BandPassFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:centerFrequency:bandwidth:)`

Initialize the band pass filter node

``` swift
public init(
        _ input: Node,
        centerFrequency: AUValue = centerFrequencyDef.defaultValue,
        bandwidth: AUValue = bandwidthDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center Frequency (Hertz) ranges from 20 to 22050 (Default: 5000)
  - bandwidth: Bandwidth (Cents) ranges from 100 to 12000 (Default: 600)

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

### `centerFrequencyDef`

Specification details for centerFrequency

``` swift
public static let centerFrequencyDef 
```

### `centerFrequency`

Center Frequency (Hertz) ranges from 20 to 22050 (Default:​ 5000)

``` swift
@Parameter(centerFrequencyDef) public var centerFrequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
public static let bandwidthDef 
```

### `bandwidth`

Bandwidth (Cents) ranges from 100 to 12000 (Default:​ 600)

``` swift
@Parameter(bandwidthDef) public var bandwidth: AUValue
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
