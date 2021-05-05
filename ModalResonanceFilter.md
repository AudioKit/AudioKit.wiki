# ModalResonanceFilter

A modal resonance filter used for modal synthesis. Plucked and bell sounds can be created
using  passing an impulse through a combination of modal filters.

``` swift
public class ModalResonanceFilter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:frequency:qualityFactor:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = 500.0,
        qualityFactor: AUValue = 50.0
        ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Resonant frequency of the filter.
  - qualityFactor: Quality factor of the filter. Roughly equal to Q/frequency.

## Properties

### `ComponentDescription`

Unique four-letter identifier "modf"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Resonant frequency of the filter.

``` swift
@Parameter public var frequency: AUValue
```

### `qualityFactorDef`

Specification details for qualityFactor

``` swift
public static let qualityFactorDef 
```

### `qualityFactor`

Quality factor of the filter. Roughly equal to Q/frequency.

``` swift
@Parameter public var qualityFactor: AUValue
```
