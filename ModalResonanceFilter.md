# ModalResonanceFilter

A modal resonance filter used for modal synthesis. Plucked and bell sounds can be created
using  passing an impulse through a combination of modal filters.

``` swift
public class ModalResonanceFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:frequency:qualityFactor:)`

Initialize this filter node

``` swift
public init(_ input: Node, frequency: AUValue = 500.0, qualityFactor: AUValue = 50.0)
```

#### Parameters

  - input: Input node to process
  - frequency: Resonant frequency of the filter.
  - qualityFactor: Quality factor of the filter. Roughly equal to Q/frequency.

## Properties

### `ComponentDescription`

Unique four-letter identifier "modf"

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

Resonant frequency of the filter.

``` swift
var frequency: AUValue
```

### `qualityFactorDef`

Specification details for qualityFactor

``` swift
let qualityFactorDef
```

### `qualityFactor`

Quality factor of the filter. Roughly equal to Q/frequency.

``` swift
var qualityFactor: AUValue
```
