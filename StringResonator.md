# StringResonator

StringResonator passes the input through a network composed of comb,
low-pass and all-pass filters, similar to the one used in some versions of the
Karplus-Strong algorithm, creating a string resonator effect. The fundamental frequency
of the “string” is controlled by the fundamentalFrequency.  
This operation can be used to simulate sympathetic resonances to an input signal.

``` swift
public class StringResonator: Node, AudioUnitContainer, Toggleable 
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

### `init(_:fundamentalFrequency:feedback:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        fundamentalFrequency: AUValue = 100,
        feedback: AUValue = 0.95
        ) 
```

#### Parameters

  - input: Input node to process
  - fundamentalFrequency: Fundamental frequency of string.
  - feedback: Feedback amount (value between 0-1). A value close to 1 creates a slower decay and a more pronounced resonance. Small values may leave the input signal unaffected. Depending on the filter frequency, typical values are \> .9.

## Properties

### `ComponentDescription`

Unique four-letter identifier "stre"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `fundamentalFrequencyDef`

Specification details for fundamentalFrequency

``` swift
public static let fundamentalFrequencyDef 
```

### `fundamentalFrequency`

Fundamental frequency of string.

``` swift
@Parameter public var fundamentalFrequency: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback amount (value between 0-1). A value close to 1 creates a slower decay and a more pronounced resonance. Small values may leave the input signal unaffected. Depending on the filter frequency, typical values are \> .9.

``` swift
@Parameter public var feedback: AUValue
```
