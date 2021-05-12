# DynamicRangeCompressor

Dynamic range compressor from Faust

``` swift
public class DynamicRangeCompressor: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:ratio:threshold:attackDuration:releaseDuration:)`

Initialize this compressor node

``` swift
public init(
        _ input: Node,
        ratio: AUValue = ratioDef.defaultValue,
        threshold: AUValue = thresholdDef.defaultValue,
        attackDuration: AUValue = attackDurationDef.defaultValue,
        releaseDuration: AUValue = releaseDurationDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - ratio: Ratio to compress with, a value \> 1 will compress
  - threshold: Threshold (in dB) 0 = max
  - attackDuration: Attack duration
  - releaseDuration: Release Duration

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

### `ratioDef`

Specification details for ratio

``` swift
public static let ratioDef 
```

### `ratio`

Ratio to compress with, a value \> 1 will compress

``` swift
@Parameter(ratioDef) public var ratio: AUValue
```

### `thresholdDef`

Specification details for threshold

``` swift
public static let thresholdDef 
```

### `threshold`

Threshold (in dB) 0 = max

``` swift
@Parameter(thresholdDef) public var threshold: AUValue
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Attack duration

``` swift
@Parameter(attackDurationDef) public var attackDuration: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Release Duration

``` swift
@Parameter(releaseDurationDef) public var releaseDuration: AUValue
```
