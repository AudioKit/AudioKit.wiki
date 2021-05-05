# Expander

AudioKit version of Apple's DynamicsProcessor Audio Unit's Expansion Components

``` swift
open class Expander: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:expansionRatio:expansionThreshold:attackTime:releaseTime:masterGain:)`

Initialize the dynamics processor node

``` swift
public init(
        _ input: Node,
        expansionRatio: AUValue = 2,
        expansionThreshold: AUValue = 2,
        attackTime: AUValue = 0.001,
        releaseTime: AUValue = 0.05,
        masterGain: AUValue = 0) 
```

#### Parameters

  - input: Input node to process
  - expansionRatio: Expansion Ratio (rate) ranges from 1 to 50.0 (Default: 2)
  - expansionThreshold: Expansion Threshold (rate) ranges from 1 to 50.0 (Default: 2)
  - attackTime: Attack Time (secs) ranges from 0.0001 to 0.2 (Default: 0.001)
  - releaseTime: Release Time (secs) ranges from 0.01 to 3 (Default: 0.05)
  - masterGain: Master Gain (dB) ranges from -40 to 40 (Default: 0)

## Properties

### `expansionRatio`

Expansion Ratio (rate) ranges from 1 to 50.0 (Default:​ 2)

``` swift
@Parameter public var expansionRatio: AUValue
```

### `expansionThreshold`

Expansion Threshold (rate) ranges from 1 to 50.0 (Default:​ 2)

``` swift
@Parameter public var expansionThreshold: AUValue
```

### `attackTime`

Attack Time (secs) ranges from 0.0001 to 0.2 (Default:​ 0.001)

``` swift
@Parameter public var attackTime: AUValue
```

### `releaseTime`

Release Time (secs) ranges from 0.01 to 3 (Default:​ 0.05)

``` swift
@Parameter public var releaseTime: AUValue
```

### `masterGain`

Master Gain (dB) ranges from -40 to 40 (Default:​ 0)

``` swift
@Parameter public var masterGain: AUValue
```

### `compressionAmount`

Compression Amount (dB) read only

``` swift
public var compressionAmount: AUValue 
```

### `inputAmplitude`

Input Amplitude (dB) read only

``` swift
public var inputAmplitude: AUValue 
```

### `outputAmplitude`

Output Amplitude (dB) read only

``` swift
public var outputAmplitude: AUValue 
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
