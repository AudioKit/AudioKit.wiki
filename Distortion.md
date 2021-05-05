# Distortion

AudioKit version of Apple's Distortion Audio Unit

``` swift
open class Distortion: Node, Toggleable 
```

## Inheritance

[`Node`](./Node), [`Toggleable`](./Toggleable)

## Initializers

### `init(_:delay:decay:delayMix:decimation:rounding:decimationMix:linearTerm:squaredTerm:cubicTerm:polynomialMix:ringModFreq1:ringModFreq2:ringModBalance:ringModMix:softClipGain:finalMix:)`

Initialize the distortion node

``` swift
public init(
        _ input: Node,
        delay: AUValue = 0.1,
        decay: AUValue = 1.0,
        delayMix: AUValue = 50,
        decimation: AUValue = 50,
        rounding: AUValue = 0,
        decimationMix: AUValue = 50,
        linearTerm: AUValue = 50,
        squaredTerm: AUValue = 50,
        cubicTerm: AUValue = 50,
        polynomialMix: AUValue = 50,
        ringModFreq1: AUValue = 100,
        ringModFreq2: AUValue = 100,
        ringModBalance: AUValue = 50,
        ringModMix: AUValue = 0,
        softClipGain: AUValue = -6,
        finalMix: AUValue = 50) 
```

#### Parameters

  - input: Input node to process
  - delay: Delay (Milliseconds) ranges from 0.1 to 500 (Default: 0.1)
  - decay: Decay (Rate) ranges from 0.1 to 50 (Default: 1.0)
  - delayMix: Delay Mix (Percent) ranges from 0 to 100 (Default: 50)
  - decimation: Decimation (Percent) ranges from 0 to 100 (Default: 50)
  - rounding: Rounding (Percent) ranges from 0 to 100 (Default: 0)
  - decimationMix: Decimation Mix (Percent) ranges from 0 to 100 (Default: 50)
  - linearTerm: Linear Term (Percent) ranges from 0 to 100 (Default: 50)
  - squaredTerm: Squared Term (Percent) ranges from 0 to 100 (Default: 50)
  - cubicTerm: Cubic Term (Percent) ranges from 0 to 100 (Default: 50)
  - polynomialMix: Polynomial Mix (Percent) ranges from 0 to 100 (Default: 50)
  - ringModFreq1: Ring Mod Freq1 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModFreq2: Ring Mod Freq2 (Hertz) ranges from 0.5 to 8000 (Default: 100)
  - ringModBalance: Ring Mod Balance (Percent) ranges from 0 to 100 (Default: 50)
  - ringModMix: Ring Mod Mix (Percent) ranges from 0 to 100 (Default: 0)
  - softClipGain: Soft Clip Gain (dB) ranges from -80 to 20 (Default: -6)
  - finalMix: Final Mix (Percent) ranges from 0 to 100 (Default: 50)

## Properties

### `delay`

Delay (Milliseconds) ranges from 0.1 to 500 (Default:​ 0.1)

``` swift
@Parameter public var delay: AUValue
```

### `decay`

Decay (Rate) ranges from 0.1 to 50 (Default:​ 1.0)

``` swift
@Parameter public var decay: AUValue
```

### `delayMix`

Delay Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var delayMix: AUValue
```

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

### `decimationMix`

Decimation Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var decimationMix: AUValue
```

### `linearTerm`

Linear Term (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var linearTerm: AUValue
```

### `squaredTerm`

Squared Term (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var squaredTerm: AUValue
```

### `cubicTerm`

Cubic Term (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var cubicTerm: AUValue
```

### `polynomialMix`

Polynomial Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter public var polynomialMix: AUValue
```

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

### `ringModMix`

Ring Mod Mix (Percent) ranges from 0 to 100 (Default:​ 0)

``` swift
@Parameter public var ringModMix: AUValue
```

### `softClipGain`

Soft Clip Gain (dB) ranges from -80 to 20 (Default:​ -6)

``` swift
@Parameter public var softClipGain: AUValue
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
