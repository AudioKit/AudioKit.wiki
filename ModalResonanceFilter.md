# ModalResonanceFilter

A modal resonance filter used for modal synthesis. Plucked and bell sounds can be created
using  passing an impulse through a combination of modal filters.

``` swift
public class ModalResonanceFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:frequency:qualityFactor:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = frequencyDef.defaultValue,
        qualityFactor: AUValue = qualityFactorDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Resonant frequency of the filter.
  - qualityFactor: Quality factor of the filter. Roughly equal to Q/frequency.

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

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Resonant frequency of the filter.

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `qualityFactorDef`

Specification details for qualityFactor

``` swift
public static let qualityFactorDef 
```

### `qualityFactor`

Quality factor of the filter. Roughly equal to Q/frequency.

``` swift
@Parameter(qualityFactorDef) public var qualityFactor: AUValue
```
