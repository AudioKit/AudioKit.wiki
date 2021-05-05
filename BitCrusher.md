# BitCrusher

This will digitally degrade a signal.

``` swift
public class BitCrusher: Node, AudioUnitContainer, Toggleable 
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

### `init(_:bitDepth:sampleRate:)`

Initialize this bitcrusher node

``` swift
public init(
        _ input: Node,
        bitDepth: AUValue = 8,
        sampleRate: AUValue = 10_000
        ) 
```

#### Parameters

  - input: Input node to process
  - bitDepth: The bit depth of signal output. Typically in range (1-24). Non-integer values are OK.
  - sampleRate: The sample rate of signal output.

## Properties

### `ComponentDescription`

Unique four-letter identifier "btcr"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `bitDepthDef`

Specification details for bitDepth

``` swift
public static let bitDepthDef 
```

### `bitDepth`

The bit depth of signal output. Typically in range (1-24). Non-integer values are OK.

``` swift
@Parameter public var bitDepth: AUValue
```

### `sampleRateDef`

Specification details for sampleRate

``` swift
public static let sampleRateDef 
```

### `sampleRate`

The sample rate of signal output.

``` swift
@Parameter public var sampleRate: AUValue
```
