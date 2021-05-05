# DiodeClipper

Clips a signal to a predefined limit, in a "soft" manner, using one of three
methods.

``` swift
public class DiodeClipper: Node, AudioUnitContainer, Toggleable 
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

### `init(_:cutoffFrequency:gain:)`

Initialize this clipper node

``` swift
public init(_ input: Node,
                cutoffFrequency: AUValue = 10000.0,
                gain: AUValue = 20.0
    ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff frequency
  - gain: Gain in dB

## Properties

### `ComponentDescription`

Unique four-letter identifier "dclp"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `cutoffFrequencyDef`

Specification for the cutoff frequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Filter cutoff frequency.

``` swift
@Parameter public var cutoffFrequency: AUValue
```

### `gainDef`

Specification for the gain

``` swift
public static let gainDef 
```

### `gain`

Determines the amount of gain applied to the signal before waveshaping. A value of 1 gives slight distortion.

``` swift
@Parameter public var gain: AUValue
```
