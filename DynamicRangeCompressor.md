# DynamicRangeCompressor

Dynamic range compressor from Faust

``` swift
public class DynamicRangeCompressor: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:ratio:threshold:attackDuration:releaseDuration:)`

Initialize this compressor node

``` swift
public init(_ input: Node, ratio: AUValue = 1, threshold: AUValue = 0.0, attackDuration: AUValue = 0.1, releaseDuration: AUValue = 0.1)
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
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `ratioDef`

Specification details for ratio

``` swift
let ratioDef
```

### `ratio`

Ratio to compress with, a value \> 1 will compress

``` swift
var ratio: AUValue
```

### `thresholdDef`

Specification details for threshold

``` swift
let thresholdDef
```

### `threshold`

Threshold (in dB) 0 = max

``` swift
var threshold: AUValue
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
let attackDurationDef
```

### `attackDuration`

Attack duration

``` swift
var attackDuration: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
let releaseDurationDef
```

### `releaseDuration`

Release Duration

``` swift
var releaseDuration: AUValue
```
