# ParametricEQ

AudioKit version of Apple's ParametricEQ Audio Unit

``` swift
open class ParametricEQ: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:centerFreq:q:gain:)`

Initialize the parametric eq node

``` swift
public init(
        _ input: Node,
        centerFreq: AUValue = 2000,
        q: AUValue = 1.0,
        gain: AUValue = 0) 
```

#### Parameters

  - input: Input node to process
  - centerFreq: Center Freq (Hz) ranges from 20 to 22050 (Default: 2000)
  - q: Q (Hz) ranges from 0.1 to 20 (Default: 1.0)
  - gain: Gain (dB) ranges from -20 to 20 (Default: 0)

## Properties

### `centerFreq`

Center Freq (Hz) ranges from 20 to 22050 (Default:​ 2000)

``` swift
@Parameter public var centerFreq: AUValue
```

### `q`

Q (Hz) ranges from 0.1 to 20 (Default:​ 1.0)

``` swift
@Parameter public var q: AUValue
```

### `gain`

Gain (dB) ranges from -20 to 20 (Default:​ 0)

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
