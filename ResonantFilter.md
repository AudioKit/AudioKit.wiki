# ResonantFilter

The output for reson appears to be very hot, so take caution when using this module.

``` swift
public class ResonantFilter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:frequency:bandwidth:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = 4_000.0,
        bandwidth: AUValue = 1_000.0
        ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Center frequency of the filter, or frequency position of the peak response.
  - bandwidth: Bandwidth of the filter.

## Properties

### `ComponentDescription`

Unique four-letter identifier "resn"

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

Center frequency of the filter, or frequency position of the peak response.

``` swift
@Parameter public var frequency: AUValue
```

### `bandwidthDef`

Specification details for bandwidth

``` swift
public static let bandwidthDef 
```

### `bandwidth`

Bandwidth of the filter.

``` swift
@Parameter public var bandwidth: AUValue
```
