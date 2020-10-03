# DryWetMixer

Balanceable Mix between two signals, usually used for a dry signal and wet signal

``` swift
public class DryWetMixer: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:_:balance:)`

Initialize this dry wet mixer node

``` swift
public init(_ input1: Node, _ input2: Node, balance: AUValue = 0.5)
```

#### Parameters

  - input1: 1st source
  - input2: 2nd source
  - balance: Balance Point (0 = all input1, 1 = all input2)

### `init(dry:wet:balance:)`

Initializer with dry wet labels

``` swift
public convenience init(dry: Node, wet: Node, balance: AUValue = 0.5)
```

#### Parameters

  - dry: Input 1
  - wet: Input 2
  - balance: Balance between inputs

## Properties

### `ComponentDescription`

Unique four-letter identifier "dwmx"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `balanceDef`

Specification details for balance

``` swift
let balanceDef
```

### `balance`

Balance between input signals

``` swift
var balance: AUValue
```
