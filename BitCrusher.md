# BitCrusher

This will digitally degrade a signal.

``` swift
public class BitCrusher: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:bitDepth:sampleRate:)`

Initialize this bitcrusher node

``` swift
public init(_ input: Node, bitDepth: AUValue = 8, sampleRate: AUValue = 10_000)
```

#### Parameters

  - input: Input node to process
  - bitDepth: The bit depth of signal output. Typically in range (1-24). Non-integer values are OK.
  - sampleRate: The sample rate of signal output.

## Properties

### `ComponentDescription`

Unique four-letter identifier "btcr"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `bitDepthDef`

Specification details for bitDepth

``` swift
let bitDepthDef
```

### `bitDepth`

The bit depth of signal output. Typically in range (1-24). Non-integer values are OK.

``` swift
var bitDepth: AUValue
```

### `sampleRateDef`

Specification details for sampleRate

``` swift
let sampleRateDef
```

### `sampleRate`

The sample rate of signal output.

``` swift
var sampleRate: AUValue
```
