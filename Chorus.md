# Chorus

Shane's Chorus

``` swift
public class Chorus: Node, AudioUnitContainer, Toggleable 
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

### `init(_:frequency:depth:feedback:dryWetMix:)`

Initialize this chorus node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = kChorus_DefaultFrequency,
        depth: AUValue = kChorus_DefaultDepth,
        feedback: AUValue = kChorus_DefaultFeedback,
        dryWetMix: AUValue = kChorus_DefaultDryWetMix
    ) 
```

#### Parameters

  - input: Node whose output will be processed
  - frequency: modulation frequency Hz
  - depth: depth of modulation (fraction)
  - feedback: feedback fraction
  - dryWetMix: fraction of wet signal in mix

## Properties

### `ComponentDescription`

Unique four-letter identifier "chrs"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Modulation Frequency (Hz)

``` swift
@Parameter public var frequency: AUValue
```

### `depthDef`

Specification details for depth

``` swift
public static let depthDef 
```

### `depth`

Modulation Depth (fraction)

``` swift
@Parameter public var depth: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback (fraction)

``` swift
@Parameter public var feedback: AUValue
```

### `dryWetMixDef`

Specification details for dry wet mix

``` swift
public static let dryWetMixDef 
```

### `dryWetMix`

Dry Wet Mix (fraction)

``` swift
@Parameter public var dryWetMix: AUValue
```
