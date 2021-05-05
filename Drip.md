# Drip

Physical model of the sound of dripping water.
When triggered, it will produce a droplet of water.

``` swift
public class Drip: Node, AudioUnitContainer, Toggleable 
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(intensity:dampingFactor:energyReturn:mainResonantFrequency:firstResonantFrequency:secondResonantFrequency:amplitude:)`

Initialize this drip node

``` swift
public init(
        intensity: AUValue = 10,
        dampingFactor: AUValue = 0.2,
        energyReturn: AUValue = 0,
        mainResonantFrequency: AUValue = 450,
        firstResonantFrequency: AUValue = 600,
        secondResonantFrequency: AUValue = 750,
        amplitude: AUValue = 0.3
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

### `ComponentDescription`

Unique four-letter identifier "drip"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `intensityDef`

Specification details for intensity

``` swift
public static let intensityDef 
```

### `intensity`

The intensity of the dripping sound.

``` swift
@Parameter public var intensity: AUValue
```

### `dampingFactorDef`

Specification details for dampingFactor

``` swift
public static let dampingFactorDef 
```

### `dampingFactor`

The damping factor. Maximum value is 2.0.

``` swift
@Parameter public var dampingFactor: AUValue
```

### `energyReturnDef`

Specification details for energyReturn

``` swift
public static let energyReturnDef 
```

### `energyReturn`

The amount of energy to add back into the system.

``` swift
@Parameter public var energyReturn: AUValue
```

### `mainResonantFrequencyDef`

Specification details for mainResonantFrequency

``` swift
public static let mainResonantFrequencyDef 
```

### `mainResonantFrequency`

Main resonant frequency.

``` swift
@Parameter public var mainResonantFrequency: AUValue
```

### `firstResonantFrequencyDef`

Specification details for firstResonantFrequency

``` swift
public static let firstResonantFrequencyDef 
```

### `firstResonantFrequency`

The first resonant frequency.

``` swift
@Parameter public var firstResonantFrequency: AUValue
```

### `secondResonantFrequencyDef`

Specification details for secondResonantFrequency

``` swift
public static let secondResonantFrequencyDef 
```

### `secondResonantFrequency`

The second resonant frequency.

``` swift
@Parameter public var secondResonantFrequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude.

``` swift
@Parameter public var amplitude: AUValue
```

## Methods

### `trigger()`

Trigger the sound with an optional set of parameters

``` swift
public func trigger() 
```
