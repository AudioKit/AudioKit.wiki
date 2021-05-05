# Decimator

AudioKit version of Apple's Decimator Audio Unit

``` swift
open class Decimator: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:decimation:rounding:finalMix:)`

Initialize the decimator node

``` swift
public init(
        _ input: Node,
        decimation: AUValue = 50,
        rounding: AUValue = 0,
        finalMix: AUValue = 50) 
```

#### Parameters

  - input: Input node to process
  - decimation: Decimation (Percent) ranges from 0 to 100 (Default: 50)
  - rounding: Rounding (Percent) ranges from 0 to 100 (Default: 0)
  - finalMix: Final Mix (Percent) ranges from 0 to 100 (Default: 50)

## Properties

### `decimation`

Decimation (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var decimation: AUValue
```

### `rounding`

Rounding (Percent) ranges from 0 to 100 (Default:​ 0)

``` swift
@Parameter public var rounding: AUValue
```

### `finalMix`

Final Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var finalMix: AUValue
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
