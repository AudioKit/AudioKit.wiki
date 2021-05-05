# Delay

AudioKit version of Apple's Delay Audio Unit

``` swift
public class Delay: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:time:feedback:lowPassCutoff:dryWetMix:)`

Initialize the delay node

``` swift
public init(
        _ input: Node,
        time: AUValue = 1,
        feedback: AUValue = 50,
        lowPassCutoff: AUValue = 15_000,
        dryWetMix: AUValue = 50) 
```

#### Parameters

  - input: Input audio Node to process
  - time: Delay time in seconds (Default: 1)
  - feedback: Amount of feedback, ranges from 0 to 100 (Default: 50)
  - lowPassCutoff: Low-pass cutoff frequency in Hz (Default 15000)
  - dryWetMix: Amount of unprocessed (dry) to delayed (wet) audio, ranges from 0 to 100 (Default: 50.0)

## Properties

### `dryWetMix`

Dry wet mix

``` swift
@Parameter public var dryWetMix: AUValue
```

### `time`

Delay time

``` swift
@Parameter public var time: AUValue
```

### `feedback`

Feedback

``` swift
@Parameter public var feedback: AUValue
```

### `lowPassCutoff`

Low-pass cutoff frequency

``` swift
@Parameter public var lowPassCutoff: AUValue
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
