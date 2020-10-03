# Oscillator

Reads from the table sequentially and repeatedly at given frequency.
Linear interpolation is applied for table look up from internal phase values.

``` swift
public class Oscillator: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(waveform:frequency:amplitude:detuningOffset:detuningMultiplier:)`

Initialize this oscillator node

``` swift
public init(waveform: Table = Table(.sine), frequency: AUValue = 440.0, amplitude: AUValue = 1.0, detuningOffset: AUValue = 0.0, detuningMultiplier: AUValue = 1.0)
```

#### Parameters

  - waveform: The waveform of oscillation
  - frequency: Frequency in cycles per second
  - amplitude: Output Amplitude.
  - detuningOffset: Frequency offset in Hz.
  - detuningMultiplier: Frequency detuning multiplier

## Properties

### `ComponentDescription`

Unique four-letter identifier "oscl"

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

Frequency in cycles per second

``` swift
var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
let amplitudeDef
```

### `amplitude`

Output Amplitude.

``` swift
var amplitude: AUValue
```

### `detuningOffsetDef`

Specification details for detuningOffset

``` swift
let detuningOffsetDef
```

### `detuningOffset`

Frequency offset in Hz.

``` swift
var detuningOffset: AUValue
```

### `detuningMultiplierDef`

Specification details for detuningMultiplier

``` swift
let detuningMultiplierDef
```

### `detuningMultiplier`

Frequency detuning multiplier

``` swift
var detuningMultiplier: AUValue
```
