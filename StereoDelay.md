# StereoDelay

Stereo delay-line with stereo (linked dual mono) and ping-pong modes
TODO:​ This node needs tests

``` swift
public class StereoDelay: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:time:feedback:dryWetMix:pingPong:maximumDelayTime:)`

Initialize this delay node

``` swift
public init(
        _ input: Node,
        time: AUValue = timeDef.defaultValue,
        feedback: AUValue = feedbackDef.defaultValue,
        dryWetMix: AUValue = dryWetMixDef.defaultValue,
        pingPong: Bool = (dryWetMixDef.defaultValue == 1.0),
        maximumDelayTime: AUValue = 2.0
    ) 
```

#### Parameters

  - input: Input node to process
  - time: Delay time (in seconds) This value must not exceed the maximum delay time.
  - feedback: Feedback amount. Should be a value between 0-1.
  - dryWetMix: Dry/wet mix. Should be a value between 0-1.
  - pingPong: true for ping-pong mode, false for stereo mode.
  - maximumDelayTime: The maximum delay time, in seconds.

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

### `dryWetMixDef`

Specification details for dry wet mix

``` swift
public static let dryWetMixDef 
```

### `dryWetMix`

Dry/wet mix. Should be a value between 0-1.

``` swift
@Parameter(dryWetMixDef) public var dryWetMix: AUValue
```

### `pingPongDef`

Specification details for ping pong mode

``` swift
public static let pingPongDef 
```

### `pingPong`

Ping-pong mode:​ true or false (stereo mode)

``` swift
@Parameter(pingPongDef) public var pingPong: AUValue
```
