# ThreePoleLowpassFilter

3-pole (18 db/oct slope) Low-Pass filter with resonance and tanh distortion.

``` swift
public class ThreePoleLowpassFilter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:distortion:cutoffFrequency:resonance:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        distortion: AUValue = 0.5,
        cutoffFrequency: AUValue = 1_500,
        resonance: AUValue = 0.5
        ) 
```

#### Parameters

  - input: Input node to process
  - distortion: Distortion amount.  Zero gives a clean output. Greater than zero adds tanh distortion controlled by the filter parameters, in such a way that both low cutoff and high resonance increase the distortion amount.
  - cutoffFrequency: Filter cutoff frequency in Hertz.
  - resonance: Resonance. Usually a value in the range 0-1. A value of 1.0 will self oscillate at the cutoff frequency. Values slightly greater than 1 are possible for more sustained oscillation and an “overdrive” effect.

## Properties

### `ComponentDescription`

Unique four-letter identifier "lp18"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `distortionDef`

Specification details for distortion

``` swift
public static let distortionDef 
```

### `distortion`

Distortion amount.  Zero gives a clean output. Greater than zero adds tanh distortion controlled by the filter parameters, in such a way that both low cutoff and high resonance increase the distortion amount.

``` swift
@Parameter public var distortion: AUValue
```

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Filter cutoff frequency in Hertz.

``` swift
@Parameter public var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
public static let resonanceDef 
```

### `resonance`

Resonance. Usually a value in the range 0-1. A value of 1.0 will self oscillate at the cutoff frequency. Values slightly greater than 1 are possible for more sustained oscillation and an “overdrive” effect.

``` swift
@Parameter public var resonance: AUValue
```
