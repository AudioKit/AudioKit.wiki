# HighPassFilter

AudioKit version of Apple's HighPassFilter Audio Unit

``` swift
open class HighPassFilter: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:cutoffFrequency:resonance:)`

Initialize the high pass filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = 6900,
        resonance: AUValue = 0) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff Frequency (Hz) ranges from 10 to 22050 (Default: 6900)
  - resonance: Resonance (dB) ranges from -20 to 40 (Default: 0)

## Properties

### `cutoffFrequency`

Cutoff Frequency (Hz) ranges from 10 to 22050 (Default:​ 6900)

``` swift
@Parameter public var cutoffFrequency: AUValue
```

### `resonance`

Resonance (dB) ranges from -20 to 40 (Default:​ 0)

``` swift
@Parameter public var resonance: AUValue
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
