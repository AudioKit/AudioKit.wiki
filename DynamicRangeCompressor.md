# DynamicRangeCompressor

Dynamic range compressor from Faust

``` swift
public class DynamicRangeCompressor: Node, AudioUnitContainer, Toggleable 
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

### `init(_:ratio:threshold:attackDuration:releaseDuration:)`

Initialize this compressor node

``` swift
public init(
        _ input: Node,
        ratio: AUValue = 1,
        threshold: AUValue = 0.0,
        attackDuration: AUValue = 0.1,
        releaseDuration: AUValue = 0.1
        ) 
```

#### Parameters

  - input: Input node to process
  - ratio: Ratio to compress with, a value \> 1 will compress
  - threshold: Threshold (in dB) 0 = max
  - attackDuration: Attack duration
  - releaseDuration: Release Duration

## Properties

### `ComponentDescription`

Unique four-letter identifier "cpsr"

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

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Attack duration

``` swift
@Parameter public var attackDuration: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Release Duration

``` swift
@Parameter public var releaseDuration: AUValue
```
