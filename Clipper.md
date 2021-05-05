# Clipper

Clips a signal to a predefined limit, in a "soft" manner, using one of three methods.

``` swift
public class Clipper: Node, AudioUnitContainer, Toggleable 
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

### `init(_:limit:)`

Initialize this clipper node

``` swift
public init(
        _ input: Node,
        limit: AUValue = 1.0
        ) 
```

#### Parameters

  - input: Input node to process
  - limit: Threshold / limiting value.

## Properties

### `ComponentDescription`

Unique four-letter identifier "clip"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `limitDef`

Specification details for limit

``` swift
public static let limitDef 
```

### `limit`

Threshold / limiting value.

``` swift
@Parameter public var limit: AUValue
```
