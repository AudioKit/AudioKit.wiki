# VocalTract

Based on the Pink Trombone algorithm by Neil Thapen, this implements a physical
model of the vocal tract glottal pulse wave. The tract model is based on the
classic Kelly-Lochbaum
segmented cylindrical 1d waveguide model, and the glottal pulse wave is a
LF glottal pulse model.

``` swift
public class VocalTract: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(frequency:tonguePosition:tongueDiameter:tenseness:nasality:)`

Initialize this vocal tract node

``` swift
public init(
        frequency: AUValue = frequencyDef.defaultValue,
        tonguePosition: AUValue = tonguePositionDef.defaultValue,
        tongueDiameter: AUValue = tongueDiameterDef.defaultValue,
        tenseness: AUValue = tensenessDef.defaultValue,
        nasality: AUValue = nasalityDef.defaultValue
    ) 
```

#### Parameters

  - frequency: Glottal frequency.
  - tonguePosition: Tongue position (0-1)
  - tongueDiameter: Tongue diameter (0-1)
  - tenseness: Vocal tenseness. 0 = all breath. 1=fully saturated.
  - nasality: Sets the velum size. Larger values of this creates more nasally sounds.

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

Glottal frequency.

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `tonguePositionDef`

Specification details for tonguePosition

``` swift
public static let tonguePositionDef 
```

### `tonguePosition`

Tongue position (0-1)

``` swift
@Parameter(tonguePositionDef) public var tonguePosition: AUValue
```

### `tongueDiameterDef`

Specification details for tongueDiameter

``` swift
public static let tongueDiameterDef 
```

### `tongueDiameter`

Tongue diameter (0-1)

``` swift
@Parameter(tongueDiameterDef) public var tongueDiameter: AUValue
```

### `tensenessDef`

Specification details for tenseness

``` swift
public static let tensenessDef 
```

### `tenseness`

Vocal tenseness. 0 = all breath. 1=fully saturated.

``` swift
@Parameter(tensenessDef) public var tenseness: AUValue
```

### `nasalityDef`

Specification details for nasality

``` swift
public static let nasalityDef 
```

### `nasality`

Sets the velum size. Larger values of this creates more nasally sounds.

``` swift
@Parameter(nasalityDef) public var nasality: AUValue
```
