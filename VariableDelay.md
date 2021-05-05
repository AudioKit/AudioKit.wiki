# VariableDelay

A delay line with cubic interpolation.

``` swift
public class VariableDelay: Node, AudioUnitContainer, Toggleable 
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

### `init(_:time:feedback:maximumTime:)`

Initialize this delay node

``` swift
public init(
        _ input: Node,
        time: AUValue = 0,
        feedback: AUValue = 0,
        maximumTime: AUValue = 5
        ) 
```

#### Parameters

  - input: Input node to process
  - time: Delay time (in seconds) This value must not exceed the maximum delay time.
  - feedback: Feedback amount. Should be a value between 0-1.
  - maximumTime: The maximum delay time, in seconds.

## Properties

### `ComponentDescription`

Unique four-letter identifier "vdla"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `timeDef`

Specification details for time

``` swift
public static let timeDef 
```

### `time`

Delay time (in seconds) This value must not exceed the maximum delay time.

``` swift
@Parameter public var time: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
public static let feedbackDef 
```

### `feedback`

Feedback amount. Should be a value between 0-1.

``` swift
@Parameter public var feedback: AUValue
```
