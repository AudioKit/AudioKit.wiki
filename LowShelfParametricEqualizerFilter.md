# LowShelfParametricEqualizerFilter

This is an implementation of Zoelzer's parametric equalizer filter.

``` swift
public class LowShelfParametricEqualizerFilter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:cornerFrequency:gain:q:)`

Initialize this equalizer node

``` swift
public init(
        _ input: Node,
        cornerFrequency: AUValue = 1_000,
        gain: AUValue = 1.0,
        q: AUValue = 0.707
        ) 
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
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `cornerFrequencyDef`

Specification details for cornerFrequency

``` swift
public static let cornerFrequencyDef 
```

### `cornerFrequency`

Corner frequency.

``` swift
@Parameter public var cornerFrequency: AUValue
```

### `gainDef`

Specification details for gain

``` swift
public static let gainDef 
```

### `gain`

Amount at which the corner frequency value shall be changed. A value of 1 is a flat response.

``` swift
@Parameter public var gain: AUValue
```

### `qDef`

Specification details for q

``` swift
public static let qDef 
```

### `q`

Q of the filter. sqrt(0.5) is no resonance.

``` swift
@Parameter public var q: AUValue
```
