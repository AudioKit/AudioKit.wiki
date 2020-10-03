# Chorus

Shane's Chorus

``` swift
public class Chorus: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:frequency:depth:feedback:dryWetMix:)`

Initialize this chorus node

``` swift
public init(_ input: Node, frequency: AUValue = kChorus_DefaultFrequency, depth: AUValue = kChorus_DefaultDepth, feedback: AUValue = kChorus_DefaultFeedback, dryWetMix: AUValue = kChorus_DefaultDryWetMix)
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

Modulation Frequency (Hz)

``` swift
var frequency: AUValue
```

### `depthDef`

Specification details for depth

``` swift
let depthDef
```

### `depth`

Modulation Depth (fraction)

``` swift
var depth: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
let feedbackDef
```

### `feedback`

Feedback (fraction)

``` swift
var feedback: AUValue
```

### `dryWetMixDef`

Specification details for dry wet mix

``` swift
let dryWetMixDef
```

### `dryWetMix`

Dry Wet Mix (fraction)

``` swift
var dryWetMix: AUValue
```
