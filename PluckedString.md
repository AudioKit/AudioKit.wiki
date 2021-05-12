# PluckedString

Karplus-Strong plucked string instrument.

``` swift
public class PluckedString: Node, Triggerable 
```

## Inheritance

[`Triggerable`](./Triggerable), [`Node`](./Node)

## Initializers

### `init(frequency:amplitude:lowestFrequency:)`

Initialize this pluck node

``` swift
public init(
        frequency: AUValue = frequencyDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue,
        lowestFrequency: AUValue = 110
    ) 
```

#### Parameters

  - frequency: Variable frequency. Values less than the initial frequency are doubled until greater than that.
  - amplitude: Amplitude
  - lowestFrequency: This frequency is used to allocate all the buffers needed for the delay. This should be the lowest frequency you plan on using.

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

Variable frequency. Values less than the initial frequency are doubled until greater than that.

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```

## Methods

### `trigger(frequency:amplitude:)`

Trigger the sound with a set of parameters

``` swift
public func trigger(frequency: AUValue, amplitude: AUValue = 1) 
```

#### Parameters

  - frequency: Frequency in Hz
  - amplitude: Volume
