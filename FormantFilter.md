# FormantFilter

When fed with a pulse train, it will generate a series of overlapping grains.
Overlapping will occur when 1/freq \< dec, but there is no upper limit on the number of overlaps.

``` swift
public class FormantFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:centerFrequency:attackDuration:decayDuration:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        centerFrequency: AUValue = centerFrequencyDef.defaultValue,
        attackDuration: AUValue = attackDurationDef.defaultValue,
        decayDuration: AUValue = decayDurationDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center frequency.
  - attackDuration: Impulse response attack time (in seconds).
  - decayDuration: Impulse reponse decay time (in seconds)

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

### `centerFrequencyDef`

Specification details for centerFrequency

``` swift
public static let centerFrequencyDef 
```

### `centerFrequency`

Center frequency.

``` swift
@Parameter(centerFrequencyDef) public var centerFrequency: AUValue
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Impulse response attack time (in seconds).

``` swift
@Parameter(attackDurationDef) public var attackDuration: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

### `decayDuration`

Impulse reponse decay time (in seconds)

``` swift
@Parameter(decayDurationDef) public var decayDuration: AUValue
```
