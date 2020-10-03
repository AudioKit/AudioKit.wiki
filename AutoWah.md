# AutoWah

An automatic wah effect, ported from Guitarix via Faust.

``` swift
public class AutoWah: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:wah:mix:amplitude:)`

Initialize this autoWah node

``` swift
public init(_ input: Node, wah: AUValue = 0.0, mix: AUValue = 1.0, amplitude: AUValue = 0.1)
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
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `wahDef`

Specification details for wah

``` swift
let wahDef
```

### `wah`

Wah Amount

``` swift
var wah: AUValue
```

### `mixDef`

Specification details for mix

``` swift
let mixDef
```

### `mix`

Dry/Wet Mix

``` swift
var mix: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
let amplitudeDef
```

### `amplitude`

Overall level

``` swift
var amplitude: AUValue
```
