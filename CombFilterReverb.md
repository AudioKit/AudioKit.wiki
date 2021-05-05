# CombFilterReverb

This filter reiterates input with an echo density determined by loopDuration.
The attenuation rate is independent and is determined by reverbDuration, the
reverberation duration (defined as the time in seconds for a signal to decay to 1/1000,
or 60dB down from its original amplitude). Output from a comb filter will appear
only after loopDuration seconds.

``` swift
public class CombFilterReverb: Node, AudioUnitContainer, Toggleable 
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

### `init(_:reverbDuration:loopDuration:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        reverbDuration: AUValue = 1.0,
        loopDuration: AUValue = 0.1
        ) 
```

#### Parameters

  - input: Input node to process
  - reverbDuration: The time in seconds for a signal to decay to 1/1000, or 60dB from its original amplitude. (aka RT-60).
  - loopDuration: The loop time of the filter, in seconds. This can also be thought of as the delay time. Determines frequency response curve, loopDuration \* sr/2 peaks spaced evenly between 0 and sr/2.

## Properties

### `ComponentDescription`

Unique four-letter identifier "comb"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `reverbDurationDef`

Specification details for reverbDuration

``` swift
public static let reverbDurationDef 
```

### `reverbDuration`

The time in seconds for a signal to decay to 1/1000, or 60dB from its original amplitude. (aka RT-60).

``` swift
@Parameter public var reverbDuration: AUValue
```
