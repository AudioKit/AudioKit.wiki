# RolandTB303Filter

Emulation of the Roland TB-303 filter

``` swift
public class RolandTB303Filter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:cutoffFrequency:resonance:distortion:resonanceAsymmetry:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = cutoffFrequencyDef.defaultValue,
        resonance: AUValue = resonanceDef.defaultValue,
        distortion: AUValue = distortionDef.defaultValue,
        resonanceAsymmetry: AUValue = resonanceAsymmetryDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff frequency. (in Hertz)
  - resonance: Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1.
  - distortion: Distortion. Value is typically 2.0; deviation from this can cause stability issues.
  - resonanceAsymmetry: Asymmetry of resonance. Value is between 0-1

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

Cutoff frequency. (in Hertz)

``` swift
@Parameter(cutoffFrequencyDef) public var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
public static let resonanceDef 
```

### `resonance`

Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1.

``` swift
@Parameter(resonanceDef) public var resonance: AUValue
```

### `distortionDef`

Specification details for distortion

``` swift
public static let distortionDef 
```

### `distortion`

Distortion. Value is typically 2.0; deviation from this can cause stability issues.

``` swift
@Parameter(distortionDef) public var distortion: AUValue
```

### `resonanceAsymmetryDef`

Specification details for resonanceAsymmetry

``` swift
public static let resonanceAsymmetryDef 
```

### `resonanceAsymmetry`

Asymmetry of resonance. Value is between 0-1

``` swift
@Parameter(resonanceAsymmetryDef) public var resonanceAsymmetry: AUValue
```
