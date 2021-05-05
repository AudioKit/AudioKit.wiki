# BandPassFilter

AudioKit version of Apple's BandPassFilter Audio Unit

``` swift
open class BandPassFilter: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:centerFrequency:bandwidth:)`

Initialize the band pass filter node

``` swift
public init(
        _ input: Node,
        centerFrequency: AUValue = 5000,
        bandwidth: AUValue = 600) 
```

#### Parameters

  - input: Input node to process
  - centerFrequency: Center Frequency (Hz) ranges from 20 to 22050 (Default: 5000)
  - bandwidth: Bandwidth (Cents) ranges from 100 to 12000 (Default: 600)

## Properties

### `centerFrequency`

Center Frequency (Hz) ranges from 20 to 22050 (Default:​ 5000)

``` swift
@Parameter public var centerFrequency: AUValue
```

### `bandwidth`

Bandwidth (Cents) ranges from 100 to 12000 (Default:​ 600)

``` swift
@Parameter public var bandwidth: AUValue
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
