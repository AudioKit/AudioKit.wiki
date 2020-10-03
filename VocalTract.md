# VocalTract

Based on the Pink Trombone algorithm by Neil Thapen, this implements a physical
model of the vocal tract glottal pulse wave. The tract model is based on the
classic Kelly-Lochbaum
segmented cylindrical 1d waveguide model, and the glottal pulse wave is a
LF glottal pulse model.

``` swift
public class VocalTract: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(frequency:tonguePosition:tongueDiameter:tenseness:nasality:)`

Initialize this vocal tract node

``` swift
public init(frequency: AUValue = 160.0, tonguePosition: AUValue = 0.5, tongueDiameter: AUValue = 1.0, tenseness: AUValue = 0.6, nasality: AUValue = 0.0)
```

#### Parameters

  - frequency: Glottal frequency.
  - tonguePosition: Tongue position (0-1)
  - tongueDiameter: Tongue diameter (0-1)
  - tenseness: Vocal tenseness. 0 = all breath. 1=fully saturated.
  - nasality: Sets the velum size. Larger values of this creates more nasally sounds.

## Properties

### `ComponentDescription`

Unique four-letter identifier "vocw"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification details for frequency

``` swift
let frequencyDef
```

### `frequency`

Glottal frequency.

``` swift
var frequency: AUValue
```

### `tonguePositionDef`

Specification details for tonguePosition

``` swift
let tonguePositionDef
```

### `tonguePosition`

Tongue position (0-1)

``` swift
var tonguePosition: AUValue
```

### `tongueDiameterDef`

Specification details for tongueDiameter

``` swift
let tongueDiameterDef
```

### `tongueDiameter`

Tongue diameter (0-1)

``` swift
var tongueDiameter: AUValue
```

### `tensenessDef`

Specification details for tenseness

``` swift
let tensenessDef
```

### `tenseness`

Vocal tenseness. 0 = all breath. 1=fully saturated.

``` swift
var tenseness: AUValue
```

### `nasalityDef`

Specification details for nasality

``` swift
let nasalityDef
```

### `nasality`

Sets the velum size. Larger values of this creates more nasally sounds.

``` swift
var nasality: AUValue
```
