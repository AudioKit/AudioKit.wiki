# MorphingOscillator

This is an oscillator with linear interpolation that is capable of morphing
between an arbitrary number of wavetables.

``` swift
public class MorphingOscillator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(waveformArray:frequency:amplitude:index:detuningOffset:detuningMultiplier:)`

Initialize this Morpher node

``` swift
public init(
        waveformArray: [Table] = [Table(.triangle), Table(.square), Table(.sine), Table(.sawtooth)],
        frequency: AUValue = frequencyDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue,
        index: AUValue = indexDef.defaultValue,
        detuningOffset: AUValue = detuningOffsetDef.defaultValue,
        detuningMultiplier: AUValue = detuningMultiplierDef.defaultValue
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

Frequency (in Hz)

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude (typically a value between 0 and 1).

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```

### `indexDef`

Specification details for index

``` swift
public static let indexDef 
```

### `index`

Index of the wavetable to use (fractional are okay).

``` swift
@Parameter(indexDef) public var index: AUValue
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
