# VariableDelay

A delay line with cubic interpolation.

``` swift
public class VariableDelay: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:time:feedback:maximumTime:)`

Initialize this delay node

``` swift
public init(
        _ input: Node,
        time: AUValue = timeDef.defaultValue,
        feedback: AUValue = feedbackDef.defaultValue,
        maximumTime: AUValue = 5
        ) 
```

#### Parameters

  - input: Input node to process
  - time: Delay time (in seconds) This value must not exceed the maximum delay time.
  - feedback: Feedback amount. Should be a value between 0-1.
  - maximumTime: The maximum delay time, in seconds.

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
