# EqualizerFilter

A 2nd order tunable equalization filter that provides a
peak/notch filter for building parametric/graphic equalizers.
With gain above 1, there will be a peak at the center frequency
with a width dependent on bandwidth. If gain is less than 1, a notch is
formed around the center frequency.

``` swift
public class EqualizerFilter: Node, AudioUnitContainer, Toggleable 
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:centerFrequency:bandwidth:gain:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        centerFrequency: AUValue = 1_000.0,
        bandwidth: AUValue = 100.0,
        gain: AUValue = 10.0
        ) 
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center frequency. (in Hertz)
  - bandwidth: The peak/notch bandwidth in Hertz
  - gain: The peak/notch gain

## Properties

### `ComponentDescription`

Unique four-letter identifier "eqfl"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `centerFrequencyDef`

Specification details for centerFrequency

``` swift
public static let centerFrequencyDef 
```

### `centerFrequency`

Center frequency. (in Hertz)

``` swift
@Parameter public var centerFrequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
public static let bandwidthDef 
```

### `bandwidth`

The peak/notch bandwidth in Hertz

``` swift
@Parameter public var bandwidth: AUValue
```

### `gainDef`

Specification details for gain

``` swift
public static let gainDef 
```

### `gain`

The peak/notch gain

``` swift
@Parameter public var gain: AUValue
```
