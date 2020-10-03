# VariableDelay

A delay line with cubic interpolation.

``` swift
public class VariableDelay: Node, AudioUnitContainer, Tappable, Toggleable
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Tappable`](./Tappable), [`Toggleable`](./Toggleable)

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
public init(_ input: Node, time: AUValue = 0, feedback: AUValue = 0, maximumTime: AUValue = 5)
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
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```

### `timeDef`

Specification details for time

``` swift
let timeDef
```

### `time`

Delay time (in seconds) This value must not exceed the maximum delay time.

``` swift
var time: AUValue
```

### `feedbackDef`

Specification details for feedback

``` swift
let feedbackDef
```

### `feedback`

Feedback amount. Should be a value between 0-1.

``` swift
var feedback: AUValue
```
