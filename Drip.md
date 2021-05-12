# Drip

Physical model of the sound of dripping water.
When triggered, it will produce a droplet of water.

``` swift
public class Drip: Node, Triggerable 
```

## Inheritance

[`Triggerable`](./Triggerable), [`Node`](./Node)

## Initializers

### `init(intensity:dampingFactor:energyReturn:mainResonantFrequency:firstResonantFrequency:secondResonantFrequency:amplitude:)`

Initialize this drip node

``` swift
public init(
        intensity: AUValue = intensityDef.defaultValue,
        dampingFactor: AUValue = dampingFactorDef.defaultValue,
        energyReturn: AUValue = energyReturnDef.defaultValue,
        mainResonantFrequency: AUValue = mainResonantFrequencyDef.defaultValue,
        firstResonantFrequency: AUValue = firstResonantFrequencyDef.defaultValue,
        secondResonantFrequency: AUValue = secondResonantFrequencyDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue
    ) 
```

#### Parameters

  - intensity: The intensity of the dripping sound.
  - dampingFactor: The damping factor. Maximum value is 2.0.
  - energyReturn: The amount of energy to add back into the system.
  - mainResonantFrequency: Main resonant frequency.
  - firstResonantFrequency: The first resonant frequency.
  - secondResonantFrequency: The second resonant frequency.
  - amplitude: Amplitude.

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

### `intensityDef`

Specification details for intensity

``` swift
public static let intensityDef 
```

### `intensity`

The intensity of the dripping sound.

``` swift
@Parameter(intensityDef) public var intensity: AUValue
```

### `dampingFactorDef`

Specification details for dampingFactor

``` swift
public static let dampingFactorDef 
```

### `dampingFactor`

The damping factor. Maximum value is 2.0.

``` swift
@Parameter(dampingFactorDef) public var dampingFactor: AUValue
```

### `energyReturnDef`

Specification details for energyReturn

``` swift
public static let energyReturnDef 
```

### `energyReturn`

The amount of energy to add back into the system.

``` swift
@Parameter(energyReturnDef) public var energyReturn: AUValue
```

### `mainResonantFrequencyDef`

Specification details for mainResonantFrequency

``` swift
public static let mainResonantFrequencyDef 
```

### `mainResonantFrequency`

Main resonant frequency.

``` swift
@Parameter(mainResonantFrequencyDef) public var mainResonantFrequency: AUValue
```

### `firstResonantFrequencyDef`

Specification details for firstResonantFrequency

``` swift
public static let firstResonantFrequencyDef 
```

### `firstResonantFrequency`

The first resonant frequency.

``` swift
@Parameter(firstResonantFrequencyDef) public var firstResonantFrequency: AUValue
```

### `secondResonantFrequencyDef`

Specification details for secondResonantFrequency

``` swift
public static let secondResonantFrequencyDef 
```

### `secondResonantFrequency`

The second resonant frequency.

``` swift
@Parameter(secondResonantFrequencyDef) public var secondResonantFrequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude.

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```
