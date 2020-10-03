# Reverb2

AudioKit version of Apple's Reverb2 Audio Unit

``` swift
public class Reverb2: Node, Toggleable
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:dryWetMix:gain:minDelayTime:maxDelayTime:decayTimeAt0Hz:decayTimeAtNyquist:randomizeReflections:)`

Initialize the reverb2 node

``` swift
public init(_ input: Node, dryWetMix: AUValue = 0.5, gain: AUValue = 0, minDelayTime: AUValue = 0.008, maxDelayTime: AUValue = 0.050, decayTimeAt0Hz: AUValue = 1.0, decayTimeAtNyquist: AUValue = 0.5, randomizeReflections: AUValue = 1)
```

#### Parameters

  - input: Input node to process
  - dryWetMix: Dry Wet Mix (CrossFade) ranges from 0 to 1 (Default: 0.5)
  - gain: Gain (Decibels) ranges from -20 to 20 (Default: 0)
  - minDelayTime: Min Delay Time (Secs) ranges from 0.0001 to 1.0 (Default: 0.008)
  - maxDelayTime: Max Delay Time (Secs) ranges from 0.0001 to 1.0 (Default: 0.050)
  - decayTimeAt0Hz: Decay Time At0 Hz (Secs) ranges from 0.001 to 20.0 (Default: 1.0)
  - decayTimeAtNyquist: Decay Time At Nyquist (Secs) ranges from 0.001 to 20.0 (Default: 0.5)
  - randomizeReflections: Randomize Reflections (Integer) ranges from 1 to 1000 (Default: 1)

## Properties

### `dryWetMix`

Dry Wet Mix (CrossFade) ranges from 0 to 1 (Default:​ 0.5)

``` swift
var dryWetMix: AUValue = 0.5
```

### `gain`

Gain (Decibels) ranges from -20 to 20 (Default:​ 0)

``` swift
var gain: AUValue = 0
```

### `minDelayTime`

Min Delay Time (Secs) ranges from 0.0001 to 1.0 (Default:​ 0.008)

``` swift
var minDelayTime: AUValue = 0.008
```

### `maxDelayTime`

Max Delay Time (Secs) ranges from 0.0001 to 1.0 (Default:​ 0.050)

``` swift
var maxDelayTime: AUValue = 0.050
```

### `decayTimeAt0Hz`

Decay Time At0 Hz (Secs) ranges from 0.001 to 20.0 (Default:​ 1.0)

``` swift
var decayTimeAt0Hz: AUValue = 1.0
```

### `decayTimeAtNyquist`

Decay Time At Nyquist (Secs) ranges from 0.001 to 20.0 (Default:​ 0.5)

``` swift
var decayTimeAtNyquist: AUValue = 0.5
```

### `randomizeReflections`

Randomize Reflections (Integer) ranges from 1 to 1000 (Default:​ 1)

``` swift
var randomizeReflections: AUValue = 1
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
