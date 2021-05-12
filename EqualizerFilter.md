# EqualizerFilter

A 2nd order tunable equalization filter that provides a
peak/notch filter for building parametric/graphic equalizers.
With gain above 1, there will be a peak at the center frequency
with a width dependent on bandwidth. If gain is less than 1, a notch is
formed around the center frequency.

``` swift
public class EqualizerFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:centerFrequency:bandwidth:gain:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        centerFrequency: AUValue = centerFrequencyDef.defaultValue,
        bandwidth: AUValue = bandwidthDef.defaultValue,
        gain: AUValue = gainDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center frequency. (in Hertz)
  - bandwidth: The peak/notch bandwidth in Hertz
  - gain: The peak/notch gain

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

The peak/notch bandwidth in Hertz

``` swift
@Parameter(bandwidthDef) public var bandwidth: AUValue
```

### `gainDef`

Specification details for gain

``` swift
public static let gainDef 
```

### `gain`

The peak/notch gain

``` swift
@Parameter(gainDef) public var gain: AUValue
```
