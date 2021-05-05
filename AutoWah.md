# AutoWah

An automatic wah effect, ported from Guitarix via Faust.

``` swift
public class AutoWah: Node, AudioUnitContainer, Toggleable 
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

### `init(_:wah:mix:amplitude:)`

Initialize this autoWah node

``` swift
public init(
        _ input: Node,
        wah: AUValue = 0.0,
        mix: AUValue = 1.0,
        amplitude: AUValue = 0.1
        ) 
```

#### Parameters

  - input: Input node to process
  - wah: Wah Amount
  - mix: Dry/Wet Mix
  - amplitude: Overall level

## Properties

### `ComponentDescription`

Unique four-letter identifier "awah"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `wahDef`

Specification details for wah

``` swift
public static let wahDef 
```

### `wah`

Wah Amount

``` swift
@Parameter public var wah: AUValue
```

### `mixDef`

Specification details for mix

``` swift
public static let mixDef 
```

### `mix`

Dry/Wet Mix

``` swift
@Parameter public var mix: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Overall level

``` swift
@Parameter public var amplitude: AUValue
```
