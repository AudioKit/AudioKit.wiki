# AmplitudeEnvelope

Triggerable classic ADSR envelope

``` swift
public class AmplitudeEnvelope: Node, AudioUnitContainer, Toggleable 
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

### `init(_:attackDuration:decayDuration:sustainLevel:releaseDuration:)`

Initialize this envelope node

``` swift
public init(
        _ input: Node,
        attackDuration: AUValue = 0.1,
        decayDuration: AUValue = 0.1,
        sustainLevel: AUValue = 1.0,
        releaseDuration: AUValue = 0.1
        ) 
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
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Attack time

``` swift
@Parameter public var attackDuration: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

### `decayDuration`

Decay time

``` swift
@Parameter public var decayDuration: AUValue
```

### `sustainLevelDef`

Specification details for sustainLevel

``` swift
public static let sustainLevelDef 
```

### `sustainLevel`

Sustain Level

``` swift
@Parameter public var sustainLevel: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Release time

``` swift
@Parameter public var releaseDuration: AUValue
```
