# HighPassButterworthFilter

These filters are Butterworth second-order IIR filters. They offer an almost flat
passband and very good precision and stopband attenuation.

``` swift
public class HighPassButterworthFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:cutoffFrequency:)`

Initialize this filter node

``` swift
public init(_ input: Node, cutoffFrequency: AUValue = 500.0)
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff frequency. (in Hertz)

## Properties

### `ComponentDescription`

Unique four-letter identifier "bthp"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
let cutoffFrequencyDef
```

### `cutoffFrequency`

Cutoff frequency. (in Hertz)

``` swift
var cutoffFrequency: AUValue
```
