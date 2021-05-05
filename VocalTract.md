# VocalTract

Based on the Pink Trombone algorithm by Neil Thapen, this implements a physical
model of the vocal tract glottal pulse wave. The tract model is based on the
classic Kelly-Lochbaum
segmented cylindrical 1d waveguide model, and the glottal pulse wave is a
LF glottal pulse model.

``` swift
public class VocalTract: Node, AudioUnitContainer, Toggleable 
```

NOTE:  This node is CPU intensitve and will drop packet if your buffer size is
too short. It requires at least 64 samples on an iPhone X, for example.

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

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
public init(
        frequency: AUValue = 160.0,
        tonguePosition: AUValue = 0.5,
        tongueDiameter: AUValue = 1.0,
        tenseness: AUValue = 0.6,
        nasality: AUValue = 0.0
    ) 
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
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Glottal frequency.

``` swift
@Parameter public var frequency: AUValue
```

### `tonguePositionDef`

Specification details for tonguePosition

``` swift
public static let tonguePositionDef 
```

### `tonguePosition`

Tongue position (0-1)

``` swift
@Parameter public var tonguePosition: AUValue
```

### `tongueDiameterDef`

Specification details for tongueDiameter

``` swift
public static let tongueDiameterDef 
```

### `tongueDiameter`

Tongue diameter (0-1)

``` swift
@Parameter public var tongueDiameter: AUValue
```

### `tensenessDef`

Specification details for tenseness

``` swift
public static let tensenessDef 
```

### `tenseness`

Vocal tenseness. 0 = all breath. 1=fully saturated.

``` swift
@Parameter public var tenseness: AUValue
```

### `nasalityDef`

Specification details for nasality

``` swift
public static let nasalityDef 
```

### `nasality`

Sets the velum size. Larger values of this creates more nasally sounds.

``` swift
@Parameter public var nasality: AUValue
```
