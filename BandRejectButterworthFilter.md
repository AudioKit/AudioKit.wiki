# BandRejectButterworthFilter

These filters are Butterworth second-order IIR filters.
They offer an almost flat passband and very good precision and stopband attenuation.

``` swift
public class BandRejectButterworthFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:centerFrequency:bandwidth:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        centerFrequency: AUValue = centerFrequencyDef.defaultValue,
        bandwidth: AUValue = bandwidthDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center frequency. (in Hertz)
  - bandwidth: Bandwidth. (in Hertz)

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

### `centerFrequencyDef`

Specification details for centerFrequency

``` swift
public static let centerFrequencyDef 
```

### `centerFrequency`

Center frequency. (in Hertz)

``` swift
@Parameter(centerFrequencyDef) public var centerFrequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
public static let bandwidthDef 
```

### `bandwidth`

Bandwidth. (in Hertz)

``` swift
@Parameter(bandwidthDef) public var bandwidth: AUValue
```
