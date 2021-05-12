# Flanger

Stereo Flanger

``` swift
public class Flanger: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:frequency:depth:feedback:dryWetMix:)`

Initialize this flanger node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = frequencyDef.defaultValue,
        depth: AUValue = depthDef.defaultValue,
        feedback: AUValue = feedbackDef.defaultValue,
        dryWetMix: AUValue = dryWetMixDef.defaultValue
    ) 
```

#### Parameters

  - input: Node whose output will be processed
  - frequency: modulation frequency Hz
  - depth: depth of modulation (fraction)
  - feedback: feedback fraction
  - dryWetMix: fraction of wet signal in mix  - traditionally 50%, avoid changing this value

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

Specification for the frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Modulation Frequency (Hz)

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `depthDef`

Specification for the depth

``` swift
public static let depthDef 
```

### `depth`

Modulation Depth (fraction)

``` swift
@Parameter(depthDef) public var depth: AUValue
```

### `feedbackDef`

Specification for the feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback (fraction)

``` swift
@Parameter(feedbackDef) public var feedback: AUValue
```

### `dryWetMixDef`

Specification for the dry wet mix

``` swift
public static let dryWetMixDef 
```

### `dryWetMix`

Dry Wet Mix (fraction)

``` swift
@Parameter(dryWetMixDef) public var dryWetMix: AUValue
```
