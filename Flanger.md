# Flanger

Stereo Flanger

``` swift
public class Flanger: Node, AudioUnitContainer, Tappable, Toggleable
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

Initialize this flanger node

``` swift
public init(_ input: Node, frequency: AUValue = kFlanger_DefaultFrequency, depth: AUValue = kFlanger_DefaultDepth, feedback: AUValue = kFlanger_DefaultFeedback, dryWetMix: AUValue = kFlanger_DefaultDryWetMix)
```

#### Parameters

  - input: Node whose output will be processed
  - frequency: modulation frequency Hz
  - depth: depth of modulation (fraction)
  - feedback: feedback fraction
  - dryWetMix: fraction of wet signal in mix  - traditionally 50%, avoid changing this value

## Properties

### `ComponentDescription`

Unique four-letter identifier "flgr"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification for the frequency

``` swift
let frequencyDef
```

### `frequency`

Modulation Frequency (Hz)

``` swift
var frequency: AUValue
```

### `depthDef`

Specification for the depth

``` swift
let depthDef
```

### `depth`

Modulation Depth (fraction)

``` swift
var depth: AUValue
```

### `feedbackDef`

Specification for the feedback

``` swift
let feedbackDef
```

### `feedback`

Feedback (fraction)

``` swift
var feedback: AUValue
```

### `dryWetMixDef`

Specification for the dry wet mix

``` swift
let dryWetMixDef
```

### `dryWetMix`

Dry Wet Mix (fraction)

``` swift
var dryWetMix: AUValue
```
