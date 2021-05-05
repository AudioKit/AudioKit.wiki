# HighShelfFilter

AudioKit version of Apple's HighShelfFilter Audio Unit

``` swift
open class HighShelfFilter: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:cutOffFrequency:gain:)`

Initialize the high shelf filter node

``` swift
public init(
        _ input: Node,
        cutOffFrequency: AUValue = 10000,
        gain: AUValue = 0) 
```

#### Parameters

  - input: Input node to process
  - cutOffFrequency: Cut Off Frequency (Hz) ranges from 10000 to 22050 (Default: 10000)
  - gain: Gain (dB) ranges from -40 to 40 (Default: 0)

## Properties

### `cutOffFrequency`

Cut Off Frequency (Hz) ranges from 10000 to 22050 (Default:​ 10000)

``` swift
@Parameter public var cutOffFrequency: AUValue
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
