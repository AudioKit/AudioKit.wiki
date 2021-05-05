# PitchShifter

Faust-based pitch shfiter

``` swift
public class PitchShifter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:shift:windowSize:crossfade:)`

Initialize this pitchshifter node

``` swift
public init(
        _ input: Node,
        shift: AUValue = 0,
        windowSize: AUValue = 1_024,
        crossfade: AUValue = 512
        ) 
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
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `shiftDef`

Specification details for shift

``` swift
public static let shiftDef 
```

### `shift`

Pitch shift (in semitones)

``` swift
@Parameter public var shift: AUValue
```

### `windowSizeDef`

Specification details for windowSize

``` swift
public static let windowSizeDef 
```

### `windowSize`

Window size (in samples)

``` swift
@Parameter public var windowSize: AUValue
```

### `crossfadeDef`

Specification details for crossfade

``` swift
public static let crossfadeDef 
```

### `crossfade`

Crossfade (in samples)

``` swift
@Parameter public var crossfade: AUValue
```
