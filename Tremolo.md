# Tremolo

Table-lookup tremolo with linear interpolation

``` swift
public class Tremolo: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:frequency:depth:waveform:)`

Initialize this tremolo node

``` swift
public init(_ input: Node, frequency: AUValue = 10.0, depth: AUValue = 1.0, waveform: Table = Table(.positiveSine))
```

#### Parameters

  - input: Input node to process
  - frequency: Frequency (Hz)
  - depth: Depth
  - waveform: Shape of the tremolo curve

## Properties

### `ComponentDescription`

Unique four-letter identifier "trem"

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

Frequency (Hz)

``` swift
var frequency: AUValue
```

### `depthDef`

Specification details for depth

``` swift
let depthDef
```

### `depth`

Depth

``` swift
var depth: AUValue
```
