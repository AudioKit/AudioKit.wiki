# DCBlock

Implements the DC blocking filter Y\[i\] = X\[i\] - X\[i-1\] + (igain \* Y\[i-1\])  
Based on work by Perry Cook.

``` swift
public class DCBlock: Node, AudioUnitContainer, Toggleable 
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

### `init(_:)`

Initialize this filter node

``` swift
public init(
        _ input: Node
        ) 
```

#### Parameters

  - input: Input node to process

## Properties

### `ComponentDescription`

Unique four-letter identifier "dcbk"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```
