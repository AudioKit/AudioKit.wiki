# KorgLowPassFilter

Analogue model of the Korg 35 Lowpass Filter

``` swift
public class KorgLowPassFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:cutoffFrequency:resonance:saturation:)`

Initialize this filter node

``` swift
public init(_ input: Node, cutoffFrequency: AUValue = 1_000.0, resonance: AUValue = 1.0, saturation: AUValue = 0.0)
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

Filter cutoff

``` swift
var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
let resonanceDef
```

### `resonance`

Filter resonance (should be between 0-2)

``` swift
var resonance: AUValue
```

### `saturationDef`

Specification details for saturation

``` swift
let saturationDef
```

### `saturation`

Filter saturation.

``` swift
var saturation: AUValue
```
