# PitchShifter

Faust-based pitch shfiter

``` swift
public class PitchShifter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:shift:windowSize:crossfade:)`

Initialize this pitchshifter node

``` swift
public init(_ input: Node, shift: AUValue = 0, windowSize: AUValue = 1_024, crossfade: AUValue = 512)
```

#### Parameters

  - input: Input node to process
  - shift: Pitch shift (in semitones)
  - windowSize: Window size (in samples)
  - crossfade: Crossfade (in samples)

## Properties

### `ComponentDescription`

Unique four-letter identifier "pshf"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `shiftDef`

Specification details for shift

``` swift
let shiftDef
```

### `shift`

Pitch shift (in semitones)

``` swift
var shift: AUValue
```

### `windowSizeDef`

Specification details for windowSize

``` swift
let windowSizeDef
```

### `windowSize`

Window size (in samples)

``` swift
var windowSize: AUValue
```

### `crossfadeDef`

Specification details for crossfade

``` swift
let crossfadeDef
```

### `crossfade`

Crossfade (in samples)

``` swift
var crossfade: AUValue
```
