# DynaRageCompressor

DynaRage Tube Compressor | Based on DynaRage Tube Compressor RE for Reason
by Devoloop Srls

``` swift
public class DynaRageCompressor: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:ratio:threshold:attackDuration:releaseDuration:rage:rageEnabled:)`

Initialize this compressor node

``` swift
public init(
        _ input: Node,
        ratio: AUValue = ratioDef.defaultValue,
        threshold: AUValue = thresholdDef.defaultValue,
        attackDuration: AUValue = attackDurationDef.defaultValue,
        releaseDuration: AUValue = releaseDurationDef.defaultValue,
        rage: AUValue = rageDef.defaultValue,
        rageEnabled: Bool = rageEnabledDef.defaultValue == 1.0
    ) 
```

#### Parameters

  - input: Input node to process
  - ratio: Ratio to compress with, a value \> 1 will compress
  - threshold: Threshold (in dB) 0 = max
  - attackDuration: Attack duration in seconds
  - releaseDuration: Release duration in seconds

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

Specification details for attack duration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Attack dration

``` swift
@Parameter(attackDurationDef) public var attackDuration: AUValue
```

### `releaseDurationDef`

Specification details for release duration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Release duration

``` swift
@Parameter(releaseDurationDef) public var releaseDuration: AUValue
```

### `rageDef`

Specification details for rage amount

``` swift
public static let rageDef 
```

### `rage`

Rage Amount

``` swift
@Parameter(rageDef) public var rage: AUValue
```

### `rageEnabledDef`

Specification details for range enabling

``` swift
public static let rageEnabledDef 
```

### `rageEnabled`

Rage ON/OFF Switch

``` swift
@Parameter(rageEnabledDef) public var rageEnabled: Bool
```
