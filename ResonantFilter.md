# ResonantFilter

The output for reson appears to be very hot, so take caution when using this module.

``` swift
public class ResonantFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:frequency:bandwidth:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = frequencyDef.defaultValue,
        bandwidth: AUValue = bandwidthDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Center frequency of the filter, or frequency position of the peak response.
  - bandwidth: Bandwidth of the filter.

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

Center frequency of the filter, or frequency position of the peak response.

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
public static let bandwidthDef 
```

### `bandwidth`

Bandwidth of the filter.

``` swift
@Parameter(bandwidthDef) public var bandwidth: AUValue
```
