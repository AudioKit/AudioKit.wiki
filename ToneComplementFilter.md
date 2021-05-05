# ToneComplementFilter

A complement to the AKLowPassFilter.

``` swift
public class ToneComplementFilter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:halfPowerPoint:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        halfPowerPoint: AUValue = 1_000.0
        ) 
```

#### Parameters

  - input: Input node to process
  - halfPowerPoint: Half-Power Point in Hertz. Half power is defined as peak power / square root of 2.

## Properties

### `ComponentDescription`

Unique four-letter identifier "aton"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `halfPowerPointDef`

Specification details for halfPowerPoint

``` swift
public static let halfPowerPointDef 
```

### `halfPowerPoint`

Half-Power Point in Hertz. Half power is defined as peak power / square root of 2.

``` swift
@Parameter public var halfPowerPoint: AUValue
```
