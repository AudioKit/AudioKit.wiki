# PhaseDistortionOscillator

Casio-style phase distortion with "pivot point" on the X axis
This module is designed to emulate the classic phase distortion synthesis technique.
From the mid 90's. The technique reads the first and second halves of the ftbl
at different rates in order to warp the waveform. For example, pdhalf can
smoothly transition a sinewave into something approximating a sawtooth wave.

``` swift
public class PhaseDistortionOscillator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(waveform:frequency:amplitude:phaseDistortion:detuningOffset:detuningMultiplier:)`

Initialize this oscillator node

``` swift
public init(
        waveform: Table = Table(.sine),
        frequency: AUValue = frequencyDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue,
        phaseDistortion: AUValue = phaseDistortionDef.defaultValue,
        detuningOffset: AUValue = detuningOffsetDef.defaultValue,
        detuningMultiplier: AUValue = detuningMultiplierDef.defaultValue
    ) 
```

#### Parameters

  - waveform: The waveform of oscillation
  - frequency: Frequency in cycles per second
  - amplitude: Output Amplitude.
  - phaseDistortion: Amount of distortion, within the range \[-1, 1\]. 0 is no distortion.
  - detuningOffset: Frequency offset in Hz.
  - detuningMultiplier: Frequency detuning multiplier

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

Frequency in cycles per second

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Output Amplitude.

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```

### `phaseDistortionDef`

Specification details for phaseDistortion

``` swift
public static let phaseDistortionDef 
```

### `phaseDistortion`

Amount of distortion, within the range \[-1, 1\]. 0 is no distortion.

``` swift
@Parameter(phaseDistortionDef) public var phaseDistortion: AUValue
```

### `detuningOffsetDef`

Specification details for detuningOffset

``` swift
public static let detuningOffsetDef 
```

### `detuningOffset`

Frequency offset in Hz.

``` swift
@Parameter(detuningOffsetDef) public var detuningOffset: AUValue
```

### `detuningMultiplierDef`

Specification details for detuningMultiplier

``` swift
public static let detuningMultiplierDef 
```

### `detuningMultiplier`

Frequency detuning multiplier

``` swift
@Parameter(detuningMultiplierDef) public var detuningMultiplier: AUValue
```
