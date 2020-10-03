# RolandTB303Filter

Emulation of the Roland TB-303 filter

``` swift
public class RolandTB303Filter: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:cutoffFrequency:resonance:distortion:resonanceAsymmetry:)`

Initialize this filter node

``` swift
public init(_ input: Node, cutoffFrequency: AUValue = 500, resonance: AUValue = 0.5, distortion: AUValue = 2.0, resonanceAsymmetry: AUValue = 0.5)
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff frequency. (in Hertz)
  - resonance: Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1.
  - distortion: Distortion. Value is typically 2.0; deviation from this can cause stability issues.
  - resonanceAsymmetry: Asymmetry of resonance. Value is between 0-1

## Properties

### `ComponentDescription`

Unique four-letter identifier "tb3f"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `cutoffFrequencyDef`

Specification details for cutoffFrequency

``` swift
let cutoffFrequencyDef
```

### `cutoffFrequency`

Cutoff frequency. (in Hertz)

``` swift
var cutoffFrequency: AUValue
```

### `resonanceDef`

Specification details for resonance

``` swift
let resonanceDef
```

### `resonance`

Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1.

``` swift
var resonance: AUValue
```

### `distortionDef`

Specification details for distortion

``` swift
let distortionDef
```

### `distortion`

Distortion. Value is typically 2.0; deviation from this can cause stability issues.

``` swift
var distortion: AUValue
```

### `resonanceAsymmetryDef`

Specification details for resonanceAsymmetry

``` swift
let resonanceAsymmetryDef
```

### `resonanceAsymmetry`

Asymmetry of resonance. Value is between 0-1

``` swift
var resonanceAsymmetry: AUValue
```
