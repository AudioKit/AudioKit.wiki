# AutoPanner

Table-lookup panning with linear interpolation

``` swift
public class AutoPanner: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:frequency:depth:waveform:)`

Initialize this auto panner node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = frequencyDef.defaultValue,
        depth: AUValue = depthDef.defaultValue,
        waveform: Table = Table(.positiveSine)
        ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Frequency (Hz)
  - depth: Depth
  - waveform: Shape of the curve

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

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Frequency (Hz)

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `depthDef`

Specification details for depth

``` swift
public static let depthDef 
```

### `depth`

Depth

``` swift
@Parameter(depthDef) public var depth: AUValue
```
