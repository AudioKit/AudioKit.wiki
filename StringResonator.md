# StringResonator

AKStringResonator passes the input through a network composed of comb,
low-pass and all-pass filters, similar to the one used in some versions of the
Karplus-Strong algorithm, creating a string resonator effect. The fundamental frequency
of the “string” is controlled by the fundamentalFrequency.  
This operation can be used to simulate sympathetic resonances to an input signal.

``` swift
public class StringResonator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:fundamentalFrequency:feedback:)`

Initialize this filter node

``` swift
public init(
        _ input: Node,
        fundamentalFrequency: AUValue = fundamentalFrequencyDef.defaultValue,
        feedback: AUValue = feedbackDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - fundamentalFrequency: Fundamental frequency of string.
  - feedback: Feedback amount (value between 0-1). A value close to 1 creates a slower decay and a more pronounced resonance. Small values may leave the input signal unaffected. Depending on the filter frequency, typical values are \> .9.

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

### `fundamentalFrequencyDef`

Specification details for fundamentalFrequency

``` swift
public static let fundamentalFrequencyDef 
```

### `fundamentalFrequency`

Fundamental frequency of string.

``` swift
@Parameter(fundamentalFrequencyDef) public var fundamentalFrequency: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback amount (value between 0-1). A value close to 1 creates a slower decay and a more pronounced resonance. Small values may leave the input signal unaffected. Depending on the filter frequency, typical values are \> .9.

``` swift
@Parameter(feedbackDef) public var feedback: AUValue
```
