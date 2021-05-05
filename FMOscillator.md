# FMOscillator

Classic FM Synthesis audio generation.

``` swift
public class FMOscillator: Node, AudioUnitContainer, Toggleable 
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

### `init(waveform:baseFrequency:carrierMultiplier:modulatingMultiplier:modulationIndex:amplitude:)`

Initialize this oscillator node

``` swift
public init(
        waveform: Table = Table(.sine),
        baseFrequency: AUValue = 440.0,
        carrierMultiplier: AUValue = 1.0,
        modulatingMultiplier: AUValue = 1.0,
        modulationIndex: AUValue = 1.0,
        amplitude: AUValue = 1.0
    ) 
```

#### Parameters

  - waveform: The waveform of oscillation
  - baseFrequency: In cycles per second, the common denominator for the carrier and modulating frequencies.
  - carrierMultiplier: This multiplied by the baseFrequency gives the carrier frequency.
  - modulatingMultiplier: This multiplied by the baseFrequency gives the modulating frequency.
  - modulationIndex: This multiplied by the modulating frequency gives the modulation amplitude.
  - amplitude: Output Amplitude.

## Properties

### `ComponentDescription`

Unique four-letter identifier "fosc"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `baseFrequencyDef`

Specification details for baseFrequency

``` swift
public static let baseFrequencyDef 
```

### `baseFrequency`

In cycles per second, the common denominator for the carrier and modulating frequencies.

``` swift
@Parameter public var baseFrequency: AUValue
```

### `carrierMultiplierDef`

Specification details for carrierMultiplier

``` swift
public static let carrierMultiplierDef 
```

### `carrierMultiplier`

This multiplied by the baseFrequency gives the carrier frequency.

``` swift
@Parameter public var carrierMultiplier: AUValue
```

### `modulatingMultiplierDef`

Specification details for modulatingMultiplier

``` swift
public static let modulatingMultiplierDef 
```

### `modulatingMultiplier`

This multiplied by the baseFrequency gives the modulating frequency.

``` swift
@Parameter public var modulatingMultiplier: AUValue
```

### `modulationIndexDef`

Specification details for modulationIndex

``` swift
public static let modulationIndexDef 
```

### `modulationIndex`

This multiplied by the modulating frequency gives the modulation amplitude.

``` swift
@Parameter public var modulationIndex: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Output Amplitude.

``` swift
@Parameter public var amplitude: AUValue
```
