# TransientShaper

Transient shaper

``` swift
public class TransientShaper: Node, AudioUnitContainer, Toggleable 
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

### `init(_:inputAmount:attackAmount:releaseAmount:outputAmount:)`

Initialize this delay node

``` swift
public init(
        _ input: Node,
        inputAmount: AUValue = 0.0,
        attackAmount: AUValue = 0.0,
        releaseAmount: AUValue = 0.0,
        outputAmount: AUValue = 0.0
    ) 
```

  - attackAmount

  - releaseAmount

  - output

#### Parameters

  - input: Input node to process

## Properties

### `ComponentDescription`

Unique four-letter identifier "trsh"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `inputAmountDef`

Specification details for input amount

``` swift
public static let inputAmountDef 
```

### `inputAmount`

Input Amount

``` swift
@Parameter public var inputAmount: AUValue
```

### `attackAmountDef`

Specification details for attack amount

``` swift
public static let attackAmountDef 
```

### `attackAmount`

Attack Amount

``` swift
@Parameter public var attackAmount: AUValue
```

### `releaseAmountDef`

Specification details for release amount

``` swift
public static let releaseAmountDef 
```

### `releaseAmount`

Release Amount

``` swift
@Parameter public var releaseAmount: AUValue
```

### `outputAmountDef`

Specification details for output amount

``` swift
public static let outputAmountDef 
```

### `outputAmount`

Output Amount

``` swift
@Parameter public var outputAmount: AUValue
```
