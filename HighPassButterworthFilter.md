# HighPassButterworthFilter

These filters are Butterworth second-order IIR filters. They offer an almost flat
passband and very good precision and stopband attenuation.

``` swift
public class HighPassButterworthFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutoffFrequency:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = cutoffFrequencyDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff frequency. (in Hertz)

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

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Cutoff frequency. (in Hertz)

``` swift
@Parameter(cutoffFrequencyDef) public var cutoffFrequency: AUValue
```
