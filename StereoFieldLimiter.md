# StereoFieldLimiter

Stereo StereoFieldLimiter

``` swift
public class StereoFieldLimiter: Node, AudioUnitContainer, Toggleable 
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

### `init(_:amount:)`

Initialize this stereo field limiter node

``` swift
public init(_ input: Node, amount: AUValue = 1) 
```

#### Parameters

  - input: Node whose output will be amplified
  - amount: limit factor (Default: 1, Minimum: 0)

## Properties

### `ComponentDescription`

Unique four-letter identifier "sflm"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `amountDef`

Specification details for amount

``` swift
public static let amountDef 
```

### `amount`

Limiting Factor

``` swift
@Parameter public var amount: AUValue
```
