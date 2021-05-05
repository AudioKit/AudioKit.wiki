# MoogLadder

Moog Ladder is an new digital implementation of the Moog ladder filter
based on the work of Antti Huovilainen, described in the paper
"Non-Linear Digital Implementation of the Moog Ladder Filter" (Proceedings of DaFX04, Univ of Napoli).
This implementation is probably a more accurate digital representation of the original analogue filter.

``` swift
public class MoogLadder: Node, AudioUnitContainer, Toggleable 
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

### `init(_:cutoffFrequency:resonance:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = 1_000,
        resonance: AUValue = 0.5
        ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Filter cutoff frequency.
  - resonance: Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1.

## Properties

### `ComponentDescription`

Unique four-letter identifier "mgld"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Filter cutoff frequency.

``` swift
@Parameter public var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
public static let resonanceDef 
```

### `resonance`

Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1.

``` swift
@Parameter public var resonance: AUValue
```
