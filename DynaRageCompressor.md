# DynaRageCompressor

DynaRage Tube Compressor | Based on DynaRage Tube Compressor RE for Reason
by Devoloop Srls

``` swift
public class DynaRageCompressor: Node, AudioUnitContainer, Toggleable 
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

### `init(_:ratio:threshold:attackDuration:releaseDuration:rage:rageEnabled:)`

Initialize this compressor node

``` swift
public init(
        _ input: Node,
        ratio: AUValue = 1,
        threshold: AUValue = 0.0,
        attackDuration: AUValue = 0.1,
        releaseDuration: AUValue = 0.1,
        rage: AUValue = 0.1,
        rageEnabled: Bool = true
    ) 
```

#### Parameters

  - input: Input node to process
  - ratio: Ratio to compress with, a value \> 1 will compress
  - threshold: Threshold (in dB) 0 = max
  - attackDuration: Attack duration in seconds
  - releaseDuration: Release duration in seconds

## Properties

### `ComponentDescription`

Unique four-letter identifier "dyrc"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `ratioDef`

Specification details for ratio

``` swift
public static let ratioDef 
```

### `ratio`

Ratio to compress with, a value \> 1 will compress

``` swift
@Parameter public var ratio: AUValue
```

### `thresholdDef`

Specification details for threshold

``` swift
public static let thresholdDef 
```

### `threshold`

Threshold (in dB) 0 = max

``` swift
@Parameter public var threshold: AUValue
```

### `attackDurationDef`

Specification details for attack duration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Attack dration

``` swift
@Parameter public var attackDuration: AUValue
```

### `releaseDurationDef`

Specification details for release duration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Release duration

``` swift
@Parameter public var releaseDuration: AUValue
```

### `rageDef`

Specification details for rage amount

``` swift
public static let rageDef 
```

### `rage`

Rage Amount

``` swift
@Parameter public var rage: AUValue
```

### `rageEnabledDef`

Specification details for range enabling

``` swift
public static let rageEnabledDef 
```

### `rageEnabled`

Rage ON/OFF Switch

``` swift
@Parameter public var rageEnabled: Bool
```
