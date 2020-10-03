# Compressor

AudioKit version of Apple's DynamicsProcessor Audio Unit's Compression Parts

``` swift
open class Compressor: Node, Toggleable
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:threshold:headRoom:attackTime:releaseTime:masterGain:)`

Initialize the dynamics processor node

``` swift
public init(_ input: Node, threshold: AUValue = -20, headRoom: AUValue = 5, attackTime: AUValue = 0.001, releaseTime: AUValue = 0.05, masterGain: AUValue = 0)
```

#### Parameters

  - input: Input node to process
  - threshold: Threshold (dB) ranges from -40 to 20 (Default: -20)
  - headRoom: Head Room (dB) ranges from 0.1 to 40.0 (Default: 5)
  - attackTime: Attack Time (secs) ranges from 0.0001 to 0.2 (Default: 0.001)
  - releaseTime: Release Time (secs) ranges from 0.01 to 3 (Default: 0.05)
  - masterGain: Master Gain (dB) ranges from -40 to 40 (Default: 0)

## Properties

### `threshold`

Threshold (dB) ranges from -40 to 20 (Default:​ -20)

``` swift
var threshold: AUValue
```

### `headRoom`

Head Room (dB) ranges from 0.1 to 40.0 (Default:​ 5)

``` swift
var headRoom: AUValue
```

### `attackTime`

Attack Time (secs) ranges from 0.0001 to 0.2 (Default:​ 0.001)

``` swift
var attackTime: AUValue
```

### `releaseTime`

Release Time (secs) ranges from 0.01 to 3 (Default:​ 0.05)

``` swift
var releaseTime: AUValue
```

### `masterGain`

Master Gain (dB) ranges from -40 to 40 (Default:​ 0)

``` swift
var masterGain: AUValue
```

### `compressionAmount`

Compression Amount (dB) read only

``` swift
var compressionAmount: AUValue
```

### `inputAmplitude`

Input Amplitude (dB) read only

``` swift
var inputAmplitude: AUValue
```

### `outputAmplitude`

Output Amplitude (dB) read only

``` swift
var outputAmplitude: AUValue
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
var isStarted = true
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
