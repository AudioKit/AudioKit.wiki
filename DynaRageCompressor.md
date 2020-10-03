# DynaRageCompressor

DynaRage Tube Compressor | Based on DynaRage Tube Compressor RE for Reason
by Devoloop Srls

``` swift
public class DynaRageCompressor: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:ratio:threshold:attackDuration:releaseDuration:rage:rageEnabled:)`

Initialize this compressor node

``` swift
public init(_ input: Node, ratio: AUValue = 1, threshold: AUValue = 0.0, attackDuration: AUValue = 0.1, releaseDuration: AUValue = 0.1, rage: AUValue = 0.1, rageEnabled: Bool = true)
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

Specification details for attack duration

``` swift
let attackDurationDef
```

### `attackDuration`

Attack dration

``` swift
var attackDuration: AUValue
```

### `releaseDurationDef`

Specification details for release duration

``` swift
let releaseDurationDef
```

### `releaseDuration`

Release duration

``` swift
var releaseDuration: AUValue
```

### `rageDef`

Specification details for rage amount

``` swift
let rageDef
```

### `rage`

Rage Amount

``` swift
var rage: AUValue
```

### `rageEnabledDef`

Specification details for range enabling

``` swift
let rageEnabledDef
```

### `rageEnabled`

Rage ON/OFF Switch

``` swift
var rageEnabled: Bool
```
