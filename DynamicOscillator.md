# DynamicOscillator

Reads from the table sequentially and repeatedly at given frequency.
Linear interpolation is applied for table look up from internal phase values.

``` swift
public class DynamicOscillator: Node, AudioUnitContainer, Toggleable 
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

### `init(waveform:frequency:tremoloFrequency:amplitude:detuningOffset:detuningMultiplier:)`

Initialize this DynamicOscillator node

``` swift
public init(
        waveform: Table = Table(.sawtooth),
        frequency: AUValue = 440.0,
        tremoloFrequency: AUValue = 1.0,
        amplitude: AUValue = 1.0,
        detuningOffset: AUValue = 0.0,
        detuningMultiplier: AUValue = 1.0)
```

#### Parameters

  - waveform: The waveform of oscillation
  - frequency: Frequency in cycles per second
  - tremoloFrequency: Tremolo frequency in cycles per second
  - amplitude: Output Amplitude.
  - detuningOffset: Frequency offset in Hz.
  - detuningMultiplier: Frequency detuning multiplier

## Properties

### `ComponentDescription`

Unique four-letter identifier "csto"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `wavetableUpdateHandler`

Callback whten the wavetable is updated

``` swift
public var wavetableUpdateHandler: ([Float]) -> Void 
```

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Frequency in cycles per second

``` swift
@Parameter public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Output Amplitude.

``` swift
@Parameter public var amplitude: AUValue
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

## Methods

### `setWaveTable(waveform:)`

Sets the wavetable of the oscillator node

``` swift
public func setWaveTable(waveform: Table) 
```

#### Parameters

  - waveform: The waveform of oscillation

### `getWavetableValues()`

Gets the floating point values stored in the oscillator's wavetable

``` swift
public func getWavetableValues() -> [Float] 
```
