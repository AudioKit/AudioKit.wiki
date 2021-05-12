# BitCrusher

This will digitally degrade a signal.

``` swift
public class BitCrusher: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:bitDepth:sampleRate:)`

Initialize this bitcrusher node

``` swift
public init(
        _ input: Node,
        bitDepth: AUValue = bitDepthDef.defaultValue,
        sampleRate: AUValue = sampleRateDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - bitDepth: The bit depth of signal output. Typically in range (1-24). Non-integer values are OK.
  - sampleRate: The sample rate of signal output.

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```

### `bitDepthDef`

Specification details for bitDepth

``` swift
public static let bitDepthDef 
```

### `bitDepth`

The bit depth of signal output. Typically in range (1-24). Non-integer values are OK.

``` swift
@Parameter(bitDepthDef) public var bitDepth: AUValue
```

### `sampleRateDef`

Specification details for sampleRate

``` swift
public static let sampleRateDef 
```

### `sampleRate`

The sample rate of signal output.

``` swift
@Parameter(sampleRateDef) public var sampleRate: AUValue
```
