# DiodeClipper

Clips a signal to a predefined limit, in a "soft" manner, using one of three
methods.

``` swift
public class DiodeClipper: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutoffFrequency:gain:)`

Initialize this clipper node

``` swift
public init(_ input: Node,
                cutoffFrequency: AUValue = cutoffFrequencyDef.defaultValue,
                gain: AUValue = gainDef.defaultValue
    ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff frequency
  - gain: Gain in dB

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

### `cutoffFrequencyDef`

Specification for the cutoff frequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Filter cutoff frequency.

``` swift
@Parameter(cutoffFrequencyDef) public var cutoffFrequency: AUValue
```

### `gainDef`

Specification for the gain

``` swift
public static let gainDef 
```

### `gain`

Determines the amount of gain applied to the signal before waveshaping. A value of 1 gives slight distortion.

``` swift
@Parameter(gainDef) public var gain: AUValue
```
