# AmplitudeEnvelope

Triggerable classic ADSR envelope

``` swift
public class AmplitudeEnvelope: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:attackDuration:decayDuration:sustainLevel:releaseDuration:)`

Initialize this envelope node

``` swift
public init(
        _ input: Node,
        attackDuration: AUValue = attackDurationDef.defaultValue,
        decayDuration: AUValue = decayDurationDef.defaultValue,
        sustainLevel: AUValue = sustainLevelDef.defaultValue,
        releaseDuration: AUValue = releaseDurationDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - attackDuration: Attack time
  - decayDuration: Decay time
  - sustainLevel: Sustain Level
  - releaseDuration: Release time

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

### `attackDurationDef`

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Attack time

``` swift
@Parameter(attackDurationDef) public var attackDuration: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

### `decayDuration`

Decay time

``` swift
@Parameter(decayDurationDef) public var decayDuration: AUValue
```

### `sustainLevelDef`

Specification details for sustainLevel

``` swift
public static let sustainLevelDef 
```

### `sustainLevel`

Sustain Level

``` swift
@Parameter(sustainLevelDef) public var sustainLevel: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Release time

``` swift
@Parameter(releaseDurationDef) public var releaseDuration: AUValue
```
