# MorphingOscillator

This is an oscillator with linear interpolation that is capable of morphing
between an arbitrary number of wavetables.

``` swift
public class MorphingOscillator: Node, AudioUnitContainer, Toggleable 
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

### `init(waveformArray:frequency:amplitude:index:detuningOffset:detuningMultiplier:)`

Initialize this Morpher node

``` swift
public init(
        waveformArray: [Table] = [Table(.triangle), Table(.square), Table(.sine), Table(.sawtooth)],
        frequency: AUValue = 440,
        amplitude: AUValue = 0.5,
        index: AUValue = 0.0,
        detuningOffset: AUValue = 0,
        detuningMultiplier: AUValue = 1
    ) 
```

#### Parameters

  - waveformArray: An array of exactly four waveforms
  - frequency: Frequency (in Hz)
  - amplitude: Amplitude (typically a value between 0 and 1).
  - index: Index of the wavetable to use (fractional are okay).
  - detuningOffset: Frequency offset in Hz.
  - detuningMultiplier: Frequency detuning multiplier

## Properties

### `ComponentDescription`

Unique four-letter identifier "morf"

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

Frequency (in Hz)

``` swift
@Parameter public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude (typically a value between 0 and 1).

``` swift
@Parameter public var amplitude: AUValue
```

### `indexDef`

Specification details for index

``` swift
public static let indexDef 
```

### `index`

Index of the wavetable to use (fractional are okay).

``` swift
@Parameter public var index: AUValue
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
