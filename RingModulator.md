# RingModulator

AudioKit version of Apple's RingModulator Audio Unit

``` swift
open class RingModulator: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:ringModFreq1:ringModFreq2:ringModBalance:finalMix:)`

Initialize the ring modulator node

``` swift
public init(
        _ input: Node,
        ringModFreq1: AUValue = 100,
        ringModFreq2: AUValue = 100,
        ringModBalance: AUValue = 50,
        finalMix: AUValue = 50) 
```

#### Parameters

  - input: Input node to process
  - ringModFreq1: Ring Mod Freq1 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModFreq2: Ring Mod Freq2 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModBalance: Ring Mod Balance (Percent) ranges from 0 to 100 (Default: 50)
  - finalMix: Final Mix (Percent) ranges from 0 to 100 (Default: 50)

## Properties

### `ringModFreq1`

Ring Mod Freq1 (Hertz) ranges from 0.5 to 8000 (Default:​ 100)

``` swift
@Parameter public var ringModFreq1: AUValue
```

### `ringModFreq2`

Ring Mod Freq2 (Hertz) ranges from 0.5 to 8000 (Default:​ 100)

``` swift
@Parameter public var ringModFreq2: AUValue
```

### `ringModBalance`

Ring Mod Balance (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var ringModBalance: AUValue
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
