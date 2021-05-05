# PluckedString

Karplus-Strong plucked string instrument.

``` swift
public class PluckedString: Node, AudioUnitContainer, Toggleable 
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

### `init(frequency:amplitude:lowestFrequency:)`

Initialize this pluck node

``` swift
public init(
        frequency: AUValue = 110,
        amplitude: AUValue = 0.5,
        lowestFrequency: AUValue = 110
    ) 
```

#### Parameters

  - frequency: Variable frequency. Values less than the initial frequency are doubled until greater than that.
  - amplitude: Amplitude
  - lowestFrequency: This frequency is used to allocate all the buffers needed for the delay. This should be the lowest frequency you plan on using.

## Properties

### `ComponentDescription`

Unique four-letter identifier "pluk"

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

Variable frequency. Values less than the initial frequency are doubled until greater than that.

``` swift
@Parameter public var frequency: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude

``` swift
@Parameter public var amplitude: AUValue
```

## Methods

### `trigger()`

Trigger the sound with current parameters

``` swift
open func trigger() 
```

### `trigger(frequency:amplitude:)`

Trigger the sound with a set of parameters

``` swift
open func trigger(frequency: AUValue, amplitude: AUValue = 1) 
```

#### Parameters

  - frequency: Frequency in Hz
  - amplitude: Volume
