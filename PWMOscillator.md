# PWMOscillator

Casio-style phase distortion with "pivot point" on the X axis This module is
designed to emulate the classic phase distortion synthesis technique. From
the mid 90's. The technique reads the first and second halves of the ftbl at
different rates in order to warp the waveform. For example, pdhalf can
smoothly transition a sinewave into something approximating a sawtooth wave.

``` swift
public class PWMOscillator: Node, AudioUnitContainer, Toggleable 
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

### `init(frequency:amplitude:pulseWidth:detuningOffset:detuningMultiplier:)`

Initialize this oscillator node

``` swift
public init(
        frequency: AUValue = 440,
        amplitude: AUValue = 1.0,
        pulseWidth: AUValue = 0.5,
        detuningOffset: AUValue = 0,
        detuningMultiplier: AUValue = 1
    ) 
```

#### Parameters

  - frequency: In cycles per second, or Hz.
  - amplitude: Output amplitude
  - pulseWidth: Duty cycle width (range 0-1).
  - detuningOffset: Frequency offset in Hz.
  - detuningMultiplier: Frequency detuning multiplier

## Properties

### `ComponentDescription`

Unique four-letter identifier "pwmo"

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

In cycles per second, or Hz.

``` swift
@Parameter public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Output amplitude

``` swift
@Parameter public var amplitude: AUValue
```

### `pulseWidthDef`

Specification details for pulseWidth

``` swift
public static let pulseWidthDef 
```

### `pulseWidth`

Duty cycle width (range 0-1).

``` swift
@Parameter public var pulseWidth: AUValue
```

### `detuningOffsetDef`

Specification details for detuningOffset

``` swift
public static let detuningOffsetDef 
```

### `detuningOffset`

Frequency offset in Hz.

``` swift
@Parameter public var detuningOffset: AUValue
```

### `detuningMultiplierDef`

Specification details for detuningMultiplier

``` swift
public static let detuningMultiplierDef 
```

### `detuningMultiplier`

Frequency detuning multiplier

``` swift
@Parameter public var detuningMultiplier: AUValue
```
