# LowShelfParametricEqualizerFilter

This is an implementation of Zoelzer's parametric equalizer filter.

``` swift
public class LowShelfParametricEqualizerFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:cornerFrequency:gain:q:)`

Initialize this equalizer node

``` swift
public init(_ input: Node, cornerFrequency: AUValue = 1_000, gain: AUValue = 1.0, q: AUValue = 0.707)
```

#### Parameters

  - input: Input node to process
  - cornerFrequency: Corner frequency.
  - gain: Amount at which the corner frequency value shall be changed. A value of 1 is a flat response.
  - q: Q of the filter. sqrt(0.5) is no resonance.

## Properties

### `ComponentDescription`

Unique four-letter identifier "peq1"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `cornerFrequencyDef`

Specification details for cornerFrequency

``` swift
let cornerFrequencyDef
```

### `cornerFrequency`

Corner frequency.

``` swift
var cornerFrequency: AUValue
```

### `gainDef`

Specification details for gain

``` swift
let gainDef
```

### `gain`

Amount at which the corner frequency value shall be changed. A value of 1 is a flat response.

``` swift
var gain: AUValue
```

### `qDef`

Specification details for q

``` swift
let qDef
```

### `q`

Q of the filter. sqrt(0.5) is no resonance.

``` swift
var q: AUValue
```
