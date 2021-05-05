# KorgLowPassFilter

Analogue model of the Korg 35 Lowpass Filter

``` swift
public class KorgLowPassFilter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:cutoffFrequency:resonance:saturation:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = 1_000.0,
        resonance: AUValue = 1.0,
        saturation: AUValue = 0.0
        ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Filter cutoff
  - resonance: Filter resonance (should be between 0-2)
  - saturation: Filter saturation.

## Properties

### `ComponentDescription`

Unique four-letter identifier "klpf"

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

Filter cutoff

``` swift
@Parameter public var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
public static let resonanceDef 
```

### `resonance`

Filter resonance (should be between 0-2)

``` swift
@Parameter public var resonance: AUValue
```

### `saturationDef`

Specification details for saturation

``` swift
public static let saturationDef 
```

### `saturation`

Filter saturation.

``` swift
@Parameter public var saturation: AUValue
```
