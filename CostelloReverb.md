# CostelloReverb

8 delay line stereo FDN reverb, with feedback matrix based upon physical
modeling scattering junction of 8 lossless waveguides of equal characteristic impedance.

``` swift
public class CostelloReverb: Node, AudioUnitContainer, Toggleable 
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

### `init(_:feedback:cutoffFrequency:)`

Initialize this reverb node

``` swift
public init(
        _ input: Node,
        feedback: AUValue = 0.6,
        cutoffFrequency: AUValue = 4_000.0
        ) 
```

#### Parameters

  - input: Input node to process
  - feedback: Feedback level in the range 0 to 1. 0.6 gives a good small 'live' room sound, 0.8 a small hall, and 0.9 a large hall. A setting of exactly 1 means infinite length, while higher values will make the opcode unstable.
  - cutoffFrequency: Low-pass cutoff frequency.

## Properties

### `ComponentDescription`

Unique four-letter identifier "rvsc"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback level in the range 0 to 1. 0.6 gives a good small 'live' room sound, 0.8 a small hall, and 0.9 a large hall. A setting of exactly 1 means infinite length, while higher values will make the opcode unstable.

``` swift
@Parameter public var feedback: AUValue
```

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Low-pass cutoff frequency.

``` swift
@Parameter public var cutoffFrequency: AUValue
```
