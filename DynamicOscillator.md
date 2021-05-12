# DynamicOscillator

Reads from the table sequentially and repeatedly at given frequency.
Linear interpolation is applied for table look up from internal phase values.

``` swift
public class DynamicOscillator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(waveform:frequency:amplitude:detuningOffset:detuningMultiplier:)`

Initialize this DynamicOscillator node

``` swift
public init(
        waveform: Table = Table(.sawtooth),
        frequency: AUValue = frequencyDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue,
        detuningOffset: AUValue = detuningOffsetDef.defaultValue,
        detuningMultiplier: AUValue = detuningMultiplierDef.defaultValue)
```

#### Parameters

  - waveform: The waveform of oscillation
  - frequency: Frequency in cycles per second
  - amplitude: Output Amplitude.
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
