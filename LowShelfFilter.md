# LowShelfFilter

AudioKit version of Apple's LowShelfFilter Audio Unit

``` swift
public class LowShelfFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutoffFrequency:gain:)`

Initialize the low shelf filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = cutoffFrequencyDef.defaultValue,
        gain: AUValue = gainDef.defaultValue
    ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff Frequency (Hertz) ranges from 10 to 200 (Default: 80)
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

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Cutoff Frequency (Hertz) ranges from 10 to 200 (Default:​ 80)

``` swift
@Parameter(cutoffFrequencyDef) public var cutoffFrequency: AUValue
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
