# PWMOscillator

Casio-style phase distortion with "pivot point" on the X axis This module is
designed to emulate the classic phase distortion synthesis technique. From
the mid 90's. The technique reads the first and second halves of the ftbl at
different rates in order to warp the waveform. For example, pdhalf can
smoothly transition a sinewave into something approximating a sawtooth wave.

``` swift
public class PWMOscillator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(frequency:amplitude:pulseWidth:detuningOffset:detuningMultiplier:)`

Initialize this oscillator node

``` swift
public init(
        frequency: AUValue = frequencyDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue,
        pulseWidth: AUValue = pulseWidthDef.defaultValue,
        detuningOffset: AUValue = detuningOffsetDef.defaultValue,
        detuningMultiplier: AUValue = detuningMultiplierDef.defaultValue
    ) 
```

#### Parameters

  - frequency: In cycles per second, or Hz.
  - amplitude: Output amplitude
  - pulseWidth: Duty cycle width (range 0-1).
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

In cycles per second, or Hz.

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Output amplitude

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```

### `pulseWidthDef`

Specification details for pulseWidth

``` swift
public static let pulseWidthDef 
```

### `pulseWidth`

Duty cycle width (range 0-1).

``` swift
@Parameter(pulseWidthDef) public var pulseWidth: AUValue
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
