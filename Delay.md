# Delay

AudioKit version of Apple's Delay Audio Unit

``` swift
public class Delay: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:time:feedback:lowPassCutoff:dryWetMix:)`

Initialize the delay node

``` swift
public init(
        _ input: Node,
        time: AUValue = timeDef.defaultValue,
        feedback: AUValue = feedbackDef.defaultValue,
        lowPassCutoff: AUValue = lowPassCutoffDef.defaultValue,
        dryWetMix: AUValue = dryWetMixDef.defaultValue) 
```

#### Parameters

  - input: Input audio Node to process
  - time: Delay time in seconds (Default: 1)
  - feedback: Amount of feedback, ranges from 0 to 100 (Default: 50)
  - lowPassCutoff: Low-pass cutoff frequency in Hz (Default 15000)
  - dryWetMix: Amount of unprocessed (dry) to delayed (wet) audio, ranges from 0 to 100 (Default: 50.0)

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

### `dryWetMixDef`

Specification details for dry wet mix

``` swift
public static let dryWetMixDef 
```

### `dryWetMix`

Dry/wet mix. Should be a value between 0-100.

``` swift
@Parameter(dryWetMixDef) public var dryWetMix: AUValue
```

### `timeDef`

Specification details for time

``` swift
public static let timeDef 
```

### `time`

Delay time (in seconds) This value must not exceed the maximum delay time.

``` swift
@Parameter(timeDef) public var time: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback amount. Should be a value between 0-1.

``` swift
@Parameter(feedbackDef) public var feedback: AUValue
```

### `lowPassCutoffDef`

Specification details for lowPassCutoff

``` swift
public static let lowPassCutoffDef 
```

### `lowPassCutoff`

Low-pass cutoff frequency Cutoff Frequency (Hertz) ranges from 10 to 200 (Default:​ 80)

``` swift
@Parameter(lowPassCutoffDef) public var lowPassCutoff: AUValue
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted = true
```

## Methods

### `start()`

Function to start, play, or activate the node, all do the same thing

``` swift
public func start() 
```

### `stop()`

Function to stop or bypass the node, both are equivalent

``` swift
public func stop() 
```
