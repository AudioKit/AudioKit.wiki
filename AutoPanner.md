# AutoPanner

Table-lookup panning with linear interpolation

``` swift
public class AutoPanner: Node, AudioUnitContainer, Toggleable 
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

### `init(_:frequency:depth:waveform:)`

Initialize this auto panner node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = 10,
        depth: AUValue = 1.0,
        waveform: Table = Table(.positiveSine)
    ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Frequency (Hz)
  - depth: Depth
  - waveform: Shape of the panner (default to sine)

## Properties

### `ComponentDescription`

Four letter unique description "apan"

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

Frequency (Hz)

``` swift
@Parameter public var frequency: AUValue
```

### `depthDef`

Specification details for depth

``` swift
public static let depthDef 
```

### `depth`

Depth

``` swift
@Parameter public var depth: AUValue
```
