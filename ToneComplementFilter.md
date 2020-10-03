# ToneComplementFilter

A complement to the AKLowPassFilter.

``` swift
public class ToneComplementFilter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:halfPowerPoint:)`

Initialize this filter node

``` swift
public init(_ input: Node, halfPowerPoint: AUValue = 1_000.0)
```

#### Parameters

  - input: Input node to process
  - halfPowerPoint: Half-Power Point in Hertz. Half power is defined as peak power / square root of 2.

## Properties

### `ComponentDescription`

Unique four-letter identifier "aton"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `halfPowerPointDef`

Specification details for halfPowerPoint

``` swift
let halfPowerPointDef
```

### `halfPowerPoint`

Half-Power Point in Hertz. Half power is defined as peak power / square root of 2.

``` swift
var halfPowerPoint: AUValue
```
