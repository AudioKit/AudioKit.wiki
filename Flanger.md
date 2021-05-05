# Flanger

Stereo Flanger

``` swift
public class Flanger: Node, AudioUnitContainer, Toggleable 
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

Initialize this flanger node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = kFlanger_DefaultFrequency,
        depth: AUValue = kFlanger_DefaultDepth,
        feedback: AUValue = kFlanger_DefaultFeedback,
        dryWetMix: AUValue = kFlanger_DefaultDryWetMix
    ) 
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
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification for the frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Modulation Frequency (Hz)

``` swift
@Parameter public var frequency: AUValue
```

### `depthDef`

Specification for the depth

``` swift
public static let depthDef 
```

### `depth`

Modulation Depth (fraction)

``` swift
@Parameter public var depth: AUValue
```

### `feedbackDef`

Specification for the feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback (fraction)

``` swift
@Parameter public var feedback: AUValue
```

### `dryWetMixDef`

Specification for the dry wet mix

``` swift
public static let dryWetMixDef 
```

### `dryWetMix`

Dry Wet Mix (fraction)

``` swift
@Parameter public var dryWetMix: AUValue
```
