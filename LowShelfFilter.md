# LowShelfFilter

AudioKit version of Apple's LowShelfFilter Audio Unit

``` swift
open class LowShelfFilter: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:cutoffFrequency:gain:)`

Initialize the low shelf filter node

``` swift
public init(
        _ input: Node,
        cutoffFrequency: AUValue = 80,
        gain: AUValue = 0) 
```

#### Parameters

  - input: Input node to process
  - cutoffFrequency: Cutoff Frequency (Hz) ranges from 10 to 200 (Default: 80)
  - gain: Gain (dB) ranges from -40 to 40 (Default: 0)

## Properties

### `cutoffFrequency`

Cutoff Frequency (Hz) ranges from 10 to 200 (Default:​ 80)

``` swift
@Parameter public var cutoffFrequency: AUValue
```

### `gain`

Gain (dB) ranges from -40 to 40 (Default:​ 0)

``` swift
@Parameter public var gain: AUValue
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
