# BandRejectButterworthFilter

These filters are Butterworth second-order IIR filters.
They offer an almost flat passband and very good precision and stopband attenuation.

``` swift
public class BandRejectButterworthFilter: Node, AudioUnitContainer, Tappable, Toggleable
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Tappable`](./Tappable), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:centerFrequency:bandwidth:)`

Initialize this filter node

``` swift
public init(_ input: Node, centerFrequency: AUValue = 3_000.0, bandwidth: AUValue = 2_000.0)
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center frequency. (in Hertz)
  - bandwidth: Bandwidth. (in Hertz)

## Properties

### `ComponentDescription`

Unique four-letter identifier "btbr"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `centerFrequencyDef`

Specification details for centerFrequency

``` swift
let centerFrequencyDef
```

### `centerFrequency`

Center frequency. (in Hertz)

``` swift
var centerFrequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
let bandwidthDef
```

### `bandwidth`

Bandwidth. (in Hertz)

``` swift
var bandwidth: AUValue
```
