# KorgLowPassFilter

Analogue model of the Korg 35 Lowpass Filter

``` swift
public class KorgLowPassFilter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutoffFrequency:resonance:saturation:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = cutoffFrequencyDef.defaultValue,
        resonance: AUValue = resonanceDef.defaultValue,
        saturation: AUValue = saturationDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Filter cutoff
  - resonance: Filter resonance (should be between 0-2)
  - saturation: Filter saturation.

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

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
public static let cutoffFrequencyDef 
```

### `cutoffFrequency`

Filter cutoff

``` swift
@Parameter(cutoffFrequencyDef) public var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
public static let resonanceDef 
```

### `resonance`

Filter resonance (should be between 0-2)

``` swift
@Parameter(resonanceDef) public var resonance: AUValue
```

### `saturationDef`

Specification details for saturation

``` swift
public static let saturationDef 
```

### `saturation`

Filter saturation.

``` swift
@Parameter(saturationDef) public var saturation: AUValue
```
