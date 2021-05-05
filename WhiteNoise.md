# WhiteNoise

White noise generator

``` swift
public class WhiteNoise: Node, AudioUnitContainer, Toggleable 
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

### `init(amplitude:)`

Initialize this noise node

``` swift
public init(
        amplitude: AUValue = 1
    ) 
```

#### Parameters

  - amplitude: Amplitude. (Value between 0-1).

## Properties

### `ComponentDescription`

Unique four-letter identifier "wnoz"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude. (Value between 0-1).

``` swift
@Parameter public var amplitude: AUValue
```
