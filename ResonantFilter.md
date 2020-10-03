# ResonantFilter

The output for reson appears to be very hot, so take caution when using this module.

``` swift
public class ResonantFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:frequency:bandwidth:)`

Initialize this filter node

``` swift
public init(_ input: Node, frequency: AUValue = 4_000.0, bandwidth: AUValue = 1_000.0)
```

#### Parameters

  - input: Input node to process
  - frequency: Center frequency of the filter, or frequency position of the peak response.
  - bandwidth: Bandwidth of the filter.

## Properties

### `ComponentDescription`

Unique four-letter identifier "resn"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification details for frequency

``` swift
let frequencyDef
```

### `frequency`

Center frequency of the filter, or frequency position of the peak response.

``` swift
var frequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
let bandwidthDef
```

### `bandwidth`

Bandwidth of the filter.

``` swift
var bandwidth: AUValue
```
