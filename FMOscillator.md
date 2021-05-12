# FMOscillator

Classic FM Synthesis audio generation.

``` swift
public class FMOscillator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(waveform:baseFrequency:carrierMultiplier:modulatingMultiplier:modulationIndex:amplitude:)`

Initialize this oscillator node

``` swift
public init(
        waveform: Table = Table(.sine),
        baseFrequency: AUValue = baseFrequencyDef.defaultValue,
        carrierMultiplier: AUValue = carrierMultiplierDef.defaultValue,
        modulatingMultiplier: AUValue = modulatingMultiplierDef.defaultValue,
        modulationIndex: AUValue = modulationIndexDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue
    ) 
```

#### Parameters

  - waveform: The waveform of oscillation
  - baseFrequency: In cycles per second, the common denominator for the carrier and modulating frequencies.
  - carrierMultiplier: This multiplied by the baseFrequency gives the carrier frequency.
  - modulatingMultiplier: This multiplied by the baseFrequency gives the modulating frequency.
  - modulationIndex: This multiplied by the modulating frequency gives the modulation amplitude.
  - amplitude: Output Amplitude.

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

### `baseFrequencyDef`

Specification details for baseFrequency

``` swift
public static let baseFrequencyDef 
```

### `baseFrequency`

In cycles per second, the common denominator for the carrier and modulating frequencies.

``` swift
@Parameter(baseFrequencyDef) public var baseFrequency: AUValue
```

### `carrierMultiplierDef`

Specification details for carrierMultiplier

``` swift
public static let carrierMultiplierDef 
```

### `carrierMultiplier`

This multiplied by the baseFrequency gives the carrier frequency.

``` swift
@Parameter(carrierMultiplierDef) public var carrierMultiplier: AUValue
```

### `modulatingMultiplierDef`

Specification details for modulatingMultiplier

``` swift
public static let modulatingMultiplierDef 
```

### `modulatingMultiplier`

This multiplied by the baseFrequency gives the modulating frequency.

``` swift
@Parameter(modulatingMultiplierDef) public var modulatingMultiplier: AUValue
```

### `modulationIndexDef`

Specification details for modulationIndex

``` swift
public static let modulationIndexDef 
```

### `modulationIndex`

This multiplied by the modulating frequency gives the modulation amplitude.

``` swift
@Parameter(modulationIndexDef) public var modulationIndex: AUValue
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
