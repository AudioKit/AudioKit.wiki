# PhaseDistortionOscillator

Casio-style phase distortion with "pivot point" on the X axis
This module is designed to emulate the classic phase distortion synthesis technique.
From the mid 90's. The technique reads the first and second halves of the ftbl
at different rates in order to warp the waveform. For example, pdhalf can
smoothly transition a sinewave into something approximating a sawtooth wave.

``` swift
public class PhaseDistortionOscillator: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(waveform:frequency:amplitude:phaseDistortion:detuningOffset:detuningMultiplier:)`

Initialize this oscillator node

``` swift
public init(waveform: Table = Table(.sine), frequency: AUValue = 440, amplitude: AUValue = 1, phaseDistortion: AUValue = 0, detuningOffset: AUValue = 0, detuningMultiplier: AUValue = 1)
```

#### Parameters

  - waveform: The waveform of oscillation
  - frequency: Frequency in cycles per second
  - amplitude: Output Amplitude.
  - phaseDistortion: Amount of distortion, within the range \[-1, 1\]. 0 is no distortion.
  - detuningOffset: Frequency offset in Hz.
  - detuningMultiplier: Frequency detuning multiplier

## Properties

### `ComponentDescription`

Unique four-letter identifier "pdho"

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

### `phaseDistortionDef`

Specification details for phaseDistortion

``` swift
let phaseDistortionDef
```

### `phaseDistortion`

Amount of distortion, within the range \[-1, 1\]. 0 is no distortion.

``` swift
var phaseDistortion: AUValue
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
