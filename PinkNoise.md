# PinkNoise

Faust-based pink noise generator

``` swift
public class PinkNoise: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(amplitude:)`

Initialize this noise node

``` swift
public init(amplitude: AUValue = 1.0)
```

#### Parameters

  - amplitude: Amplitude. (Value between 0-1).

## Properties

### `ComponentDescription`

Unique four-letter identifier "pink"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `amplitudeDef`

Specification details for amplitude

``` swift
let amplitudeDef
```

### `amplitude`

Amplitude. (Value between 0-1).

``` swift
var amplitude: AUValue
```
