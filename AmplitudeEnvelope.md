# AmplitudeEnvelope

Triggerable classic ADSR envelope

``` swift
public class AmplitudeEnvelope: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:attackDuration:decayDuration:sustainLevel:releaseDuration:)`

Initialize this envelope node

``` swift
public init(_ input: Node, attackDuration: AUValue = 0.1, decayDuration: AUValue = 0.1, sustainLevel: AUValue = 1.0, releaseDuration: AUValue = 0.1)
```

#### Parameters

  - input: Input node to process
  - attackDuration: Attack time
  - decayDuration: Decay time
  - sustainLevel: Sustain Level
  - releaseDuration: Release time

## Properties

### `ComponentDescription`

Unique four-letter identifier "adsr"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
let attackDurationDef
```

### `attackDuration`

Attack time

``` swift
var attackDuration: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
let decayDurationDef
```

### `decayDuration`

Decay time

``` swift
var decayDuration: AUValue
```

### `sustainLevelDef`

Specification details for sustainLevel

``` swift
let sustainLevelDef
```

### `sustainLevel`

Sustain Level

``` swift
var sustainLevel: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
let releaseDurationDef
```

### `releaseDuration`

Release time

``` swift
var releaseDuration: AUValue
```
