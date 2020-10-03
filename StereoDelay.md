# StereoDelay

Stereo delay-line with stereo (linked dual mono) and ping-pong modes

``` swift
public class StereoDelay: Node, AudioUnitContainer, Tappable, Toggleable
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

### `init(_:maximumDelayTime:time:feedback:dryWetMix:pingPong:)`

Initialize this delay node

``` swift
public init(_ input: Node, maximumDelayTime: AUValue = 2.0, time: AUValue = 0, feedback: AUValue = 0, dryWetMix: AUValue = 0.5, pingPong: Bool = false)
```

#### Parameters

  - input: Input node to process
  - maximumDelayTime: The maximum delay time, in seconds.
  - time: Delay time (in seconds) This value must not exceed the maximum delay time.
  - feedback: Feedback amount. Should be a value between 0-1.
  - dryWetMix: Dry/wet mix. Should be a value between 0-1.
  - pingPong: true for ping-pong mode, false for stereo mode.

## Properties

### `ComponentDescription`

Unique four-letter identifier "sdly"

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

### `dryWetMixDef`

Specification details for dry wet mix

``` swift
let dryWetMixDef
```

### `dryWetMix`

Dry/wet mix. Should be a value between 0-1.

``` swift
var dryWetMix: AUValue
```

### `pingPongDef`

Specification details for ping pong mode

``` swift
let pingPongDef
```

### `pingPong`

Ping-pong mode:​ true or false (stereo mode)

``` swift
var pingPong: AUValue
```
